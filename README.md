# LAB 6: Scanning (Individual)

Name: Muhammad Azim Danial Bin Nor Halim
Class: L01-B03_52215226066
Course: IKB21403 Vulnerability Analysis

All scans in this lab were done from my Kali Linux VM (VirtualBox). I only scanned my own machine (localhost) and scanme.nmap.org, which the Nmap project allows people to scan for practice.

---

## Lab A: Nmap

### Step 1 - Update tools and make the folder

First I updated Kali and made a folder for the lab.

```bash
sudo apt update
mkdir lab
cd lab
mkdir http-server
cd http-server
```

### Step 2 - Make a simple web page and start a web server

I made a small HTML page and started a Python web server on port 8000. This gives me my own target to scan.

```bash
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.htm
python3 -m http.server 8000
```

![HTTP server running](images/01-labA-server.png)

The server is running on port 8000.

### Step 3 - Basic scan on port 8000

```bash
sudo nmap -p 8000 localhost
```

![nmap -p 8000](images/02-labA-basic-scan.png)

Output: port 8000/tcp is open and the service is called http-alt. Nmap only gives this name because port 8000 is usually used for that. It does not really check what program is running.

### Step 4 - Scan again with different options

| Command | What it does | What I got |
|---|---|---|
| `sudo nmap -sV -p 8000 localhost` | Finds the service version | http SimpleHTTPServer 0.6 (Python 3.13.12), took 6.67 seconds |
| `sudo nmap -v -p 8000 localhost` | Shows more detail | "Initiating SYN Stealth Scan", "Discovered open port 8000/tcp", 1 packet sent and 2 received |
| `sudo nmap -sT -p 8000 localhost` | Full TCP connect scan | 8000/tcp open http-alt |

![-sV](images/03-labA-sV.png)
![-v](images/04-labA-v.png)
![-sT](images/05-labA-sT.png)
![Server log](images/06-labA-server-log.png)

Is there a difference in the output? Yes. All four scans say port 8000 is open, but each one gives different information.

- With -sV, Nmap found the real program and version, which is SimpleHTTPServer 0.6 on Python 3.13.12. The basic scan only said http-alt.
- With -v, I can see what Nmap is doing step by step. It also shows that when I use sudo, the default scan is a SYN stealth scan and it only sent 1 packet.
- With -sT, Nmap finishes the full 3-way handshake instead of the half-open SYN scan. The result is still open.
- When I checked the web server window, I saw many requests like GET /, POST /sdk, GET /nmaplowercheck and GET /HNAP1. They came at the same time as the -sV scan. This is because -sV sends real requests to the service to guess the version. So -sV is noisy and the target can easily see it in the logs.

### Step 5 - Scan another site (scanme.nmap.org)

```bash
nmap -p 1-100 scanme.nmap.org
sudo nmap -T4 --max-retries 1 --min-rate 500 -p 1-1000 scanme.nmap.org
sudo nmap -sV -p 21,22,80 scanme.nmap.org
sudo nmap -O -p 21,22,80 scanme.nmap.org
```

![1-100](images/07-labA-scanme-1-100.png)
![1-1000](images/08-labA-scanme-1-1000.png)
![-sV other site](images/09-labA-scanme-sV.png)
![-O](images/10-labA-scanme-os.png)

What I found:
- First 100 ports: 22 (ssh) and 80 (http) are open. 21, 34, 52, 55 and 99 are closed. The other 93 are filtered.
- Ports 1 to 1000: 21, 22 and 80 are open and 997 are filtered.
- With -sV: port 22 is OpenSSH 6.6.1p1 Ubuntu, port 80 is Apache httpd 2.4.7 (Ubuntu) and port 21 is tcpwrapped. The OS is Linux.
- With -O: Nmap guessed "Oracle VirtualBox Slirp NAT bridge" (92%) and gave a warning that the result may not be reliable.

My analysis:
- My first scan of ports 1 to 1000 was very slow. It ran for more than 10 minutes and showed a "retransmission cap hit" warning. This happens because most ports are filtered by a firewall. Nmap gets no reply, so it keeps sending the probe again. After I added -T4, --max-retries 1 and --min-rate 500, the scan finished in only 5.10 seconds.
- The -sV result is the most useful one. Once we know the exact version, we can look for known vulnerabilities. OpenSSH 6.6.1 and Apache 2.4.7 are both old versions.
- The -O result is wrong. It found my VirtualBox NAT instead of the real server. My Kali goes to the internet through VirtualBox NAT, and the NAT answers some packets by itself. I think port 21 (tcpwrapped) is also from the NAT, because it showed as closed in my first scan. So scan results should always be double checked.

---

## Lab B: Metasploit - Port Scanning (SYN)

### Step 1 - Open Metasploit and search for port scanners

```bash
sudo msfconsole
search portscan
```

![search portscan](images/11-labB-search.png)

The search gave 8 modules. I picked number 6, auxiliary/scanner/portscan/syn, which is the TCP SYN Port Scanner.

### Step 2 - SYN scan on localhost port 8000

I used the same target as Nmap, which is my web server on port 8000.

```bash
use auxiliary/scanner/portscan/syn
set RHOSTS 127.0.0.1
set INTERFACE lo
set PORTS 8000
set THREADS 20
show options
run
```

![options](images/12-labB-options.png)
![result localhost](images/13-labB-syn-localhost.png)

The SYN scan finished but it did not find any open port. To check, I ran Nmap inside Metasploit on the same port, and Nmap said 8000/tcp is open. So the server was running. The problem is that the SYN module makes its own raw packets and listens for the reply with pcap, and this does not work well on the loopback (lo) interface.

To confirm the port, I used the TCP connect scanner instead.

```bash
use auxiliary/scanner/portscan/tcp
set RHOSTS 127.0.0.1
set PORTS 8000
set THREADS 20
run
```

![tcp localhost](images/14-labB-tcp-localhost.png)

This time it showed 127.0.0.1:8000 - TCP OPEN, which matches Nmap.

### Step 3 - SYN scan on scanme.nmap.org

My first try used INTERFACE eth0 and it gave the error "eth0: no IPv4 address assigned". I ran `ip -br a` and found out my internet connection is on eth1 (10.0.3.15), not eth0.

```bash
set RHOSTS 45.33.32.156
set INTERFACE eth1
set PORTS 21,22,80
set THREADS 20
run
set TIMEOUT 1000
run
```

![result scanme](images/15-labB-syn-scanme.png)

With the default timeout (500 ms), it only found ports 21 and 80. Port 22 was missing, probably because the reply came back too late. After I changed the timeout to 1000 ms, it found 21, 22 and 80 open.

### Is the result the same as Nmap?

Mostly yes. Both tools found the same open ports, which are 8000 on localhost and 21, 22 and 80 on scanme.nmap.org. But I noticed some differences.

- Metasploit only tells me which ports are open. It does not show the service name, the version, or the closed and filtered ports like Nmap does.
- The Metasploit SYN module could not scan localhost, but Nmap could.
- Metasploit needed more setup. I had to pick the right interface (eth1), use the IPv4 address, and make the timeout longer. With the default timeout it missed port 22 because it does not retry like Nmap.

In my opinion Nmap is better for normal scanning. The Metasploit scanner is handy when you are already inside Metasploit and want to go straight to exploiting.

---

## Lab C: File Analysis - Scanning Result

I downloaded Network_Scan.nessus, packet1.pcap and packet2.pcap from VLE into my Downloads folder.

### Question 1: packet1.pcap

1. I opened packet1.pcap in Wireshark. It has 41 packets and all of them are ICMP pings between 172.24.20.31 and 171.64.20.62.
2. Most packets have the normal ping data, but frame 37 (an echo reply) is different. Its data is only `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`.
3. This looks like Base64, so I decoded it in the terminal.

```bash
echo U1VDVEYyMDIze2FpX2lzX2Nvb2x9 | base64 -d
```

![packet1 icmp](images/16-q1-packet1.png)
![packet1 decode](images/17-q1-decode.png)

Flag: `SUCTF2023{ai_is_cool}`

Someone hid data inside a ping packet. This is called ICMP tunnelling. A lot of firewalls let ping through, so attackers can use it to send data out without anyone noticing.

### Question 2: packet2.pcap

1. I opened packet2.pcap in Wireshark. It has 794 packets with pings, some TCP messages on many ports, and FTP traffic.
2. With the filter `tcp.len > 0`, I could see a chat between the two hosts like "Hello", "How are you?" and "Did you ever play tic-tac-toe?". This is a hint from the movie WarGames.
3. With the filter `ftp`, I saw the client log in as anonymous with an empty password and download a file called `global_thermonuclear_war.gamerules.txt` (29 bytes).
4. With the filter `ftp-data`, I right clicked and chose Follow > TCP Stream. The file only has one line, `https://tinyurl.com/yr5zprz4`.
5. The link opens a Google Doc called "Club Tux". In the browser the text shows up as symbols, like a Pigpen cipher font. I downloaded it as plain text (File > Download > Plain text) and the real text is `char(69) char(88) char(77) char(65) char(67) char(72) char(73) char(78) char(65) char(65) char(86) char(65)`.
6. These are ASCII codes, so I changed them into letters with Python.

```bash
python3 -c "print(''.join(chr(c) for c in [69,88,77,65,67,72,73,78,65,65,86,65]))"
```

![ftp](images/18-q2-ftp.png)
![follow stream](images/19-q2-stream.png)
![doc text](images/20-q2-doc-text.png)
![decode](images/21-q2-decode.png)

Flag: `EXMACHINAAVA`

FTP sends everything in plain text. Anyone who captures the traffic can read the username, the password and the whole file. Allowing anonymous login with no password makes it even worse.

### Question 3: Interpret an Nmap Output

1 and 2. What an attacker can do with each port, and the likely vulnerabilities

| Port | Service | What an attacker can do | Likely vulnerability |
|---|---|---|---|
| 21/tcp | vsftpd 2.3.4 | Log in, upload or download files, sniff the password since FTP is not encrypted | vsftpd 2.3.4 backdoor (CVE-2011-2523). A username ending with `:)` opens a root shell on port 6200 |
| 22/tcp | OpenSSH 5.3p1 | Brute force the login and get a remote shell | Old version with username enumeration (CVE-2016-6210) and other old bugs |
| 80/tcp | Apache 2.2.8 | Attack the website (SQL injection, XSS, directory listing) or DoS | End of life version with many known CVEs, for example the Range header DoS (CVE-2011-3192) |
| 139/tcp | NetBIOS-SSN | Find user names, shared folders and computer names | Null session and information leak |
| 445/tcp | SMB, Windows 7 SP1 | Read shared files or run code remotely | MS17-010 EternalBlue (CVE-2017-0144) |

3. Highest risk

I think port 445 (Windows 7 SMB) is the highest risk. EternalBlue lets an attacker run code as SYSTEM without logging in. It can also spread by itself like a worm, which is what WannaCry did, and there is a ready Metasploit module for it. Port 21 (vsftpd 2.3.4) is almost as bad, because the backdoor gives a root shell straight away.

4. Attack path

1. Run `nmap -sV` to find the services and versions.
2. Attack port 445 with `exploit/windows/smb/ms17_010_eternalblue`, or port 21 with `exploit/unix/ftp/vsftpd_234_backdoor`, to get a shell.
3. Dump the passwords or password hashes from that machine.
4. Try those passwords on SSH (22) and the website (80), then move to other machines in the network.

5. Remediation

- Upgrade vsftpd to the newest version, or use SFTP instead of FTP.
- Upgrade OpenSSH, turn off root login, use SSH keys and add fail2ban.
- Upgrade Apache to the latest 2.4 and remove modules that are not used.
- Install the MS17-010 patch, turn off SMBv1, block ports 139 and 445 from outside, and move away from Windows 7 because it is no longer supported.
- Close every port that is not needed and put a firewall in front.

### Question 4: OS Fingerprinting (TTL)

| Image | TTL | OS |
|---|---|---|
| Image 1 | 64 | Linux / Unix (macOS also uses 64) |
| Image 2 | 255 | Network device such as a Cisco router (or Solaris) |
| Image 3 | 128 | Windows |

Every operating system starts with its own default TTL. Each router on the way takes away 1, so I look for the closest default value (64, 128 or 255) to guess the OS.

### Question 5: Nessus file (Ghostcat)

Nessus is not installed in my Kali. A .nessus file is just an XML file, so I searched for the Ghostcat finding inside it with grep. Then I used searchsploit to look for exploits.

```bash
grep -m1 -A 12 'pluginName="Apache Tomcat AJP Connector Request Injection (Ghostcat)"' ~/Downloads/Network_Scan.nessus
searchsploit ghostcat
```

![nessus ghostcat](images/22-q5-ghostcat.png)
![searchsploit](images/23-q5-searchsploit.png)

| Question | Answer |
|---|---|
| Target host | 192.168.232.139 |
| 1. Affected port | 8009 (AJP13) |
| 2. Affected protocol | TCP |
| 3. CVSS score | CVSS v3.0 base score 9.8 (Critical) and CVSS v2 7.5. Nessus rates it High with a VPR of 9.6 |
| 4. Exploit | Yes. Nessus says an exploit is available and Nessus itself managed to exploit it. Searchsploit found two, Exploit-DB 48143 (Python, 48143.py) and Exploit-DB 49039 (Metasploit, 49039.rb) |
| 5. CVE | CVE-2020-1938 (also CVE-2020-1745) |

Ghostcat is a bug in the Tomcat AJP connector on port 8009. An attacker who is not logged in can read files from the web app, like WEB-INF/web.xml. If the server also lets users upload files, it can lead to remote code execution. To fix it, upgrade Tomcat to 7.0.100, 8.5.51, 9.0.31 or newer. Another fix is to turn off AJP if it is not used, or set a secret and only allow it on localhost.

---

## Summary

| Part | Result |
|---|---|
| Lab A | Port 8000 open on localhost (SimpleHTTPServer 0.6). scanme.nmap.org has 21, 22, 80 open (OpenSSH 6.6.1p1, Apache 2.4.7) |
| Lab B | Metasploit TCP scan found 8000 open. SYN scan found 21, 22, 80 on scanme.nmap.org, same as Nmap |
| Q1 | `SUCTF2023{ai_is_cool}` hidden as Base64 inside an ICMP packet |
| Q2 | `EXMACHINAAVA` from FTP file, then tinyurl, then Google Doc ASCII codes |
| Q3 | Highest risk is SMB EternalBlue (MS17-010), vsftpd 2.3.4 backdoor is next |
| Q4 | TTL 64 is Linux, 255 is a network device, 128 is Windows |
| Q5 | Ghostcat, port 8009 TCP, CVSS 9.8, exploit available, CVE-2020-1938 |

## Conclusion

In this lab I learned how to use Nmap and Metasploit to find open ports and services, and how to read pcap and Nessus files. Nmap gives a lot more detail, like versions and OS, while the Metasploit SYN scanner only shows open ports and needs more setup. The packet files showed me how data can be hidden in ping packets and how FTP leaks everything in plain text. I also saw that old services like vsftpd 2.3.4, Windows 7 SMB and Tomcat AJP are very dangerous and should be patched quickly.
