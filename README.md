# tryhackme-writeup-directory
CTF Writeup: Directory DFIR Room - TryHackMe
Focus: Network traffic analysis, Kerberos attacks, Windows forensics

Challenge Walkthrough
Initial Reconnaissance Analysis
The challenge began with analyzing a PCAP file containing evidence of an attack. The first step involved identifying the initial reconnaissance phase:

Port Scanning Detection: Quick analysis shows  SYN requests with RST-ACK responses
TShark command was used to filter SYN-ACK responses that indicate open port.
tshark -r traffic-1725627206938.pcap -c 3610 -T fields -e tcp.srcport -Y "tcp.flags.syn == 1 && tcp.flags.ack == 1" | sort -n | paste -sd ','
Q1: Open Ports Found: 53, 80, 88, 135, 139, 389, 445, 464, 593, 636, 3268, 3269, 5357

Kerberos Attack Investigation
After the port scan, the attacker focused on Kerberos authentication:

Authentication Attempts: Packets 4667-4785 showed multiple failed logins
Agin tsahrk can be used or just the packet details reveal the answer for question 2.
tshark -r traffic-1725627206938.pcap -Y "kerberos" -T fields -e kerberos.CNameString -e kerberos.crealm
Q2:  User larry.doe@directory.thm
<img width="2346" height="991" alt="Screenshot 2025-10-30 154651" src="https://github.com/user-attachments/assets/b7005850-da81-4759-9da6-9f6c9c27ed15" />


Hash Extraction and Cracking
The attacker captured Kerberos credentials:

Hash Location: Packet 4817 contained the successful AS-REQ

Hash Extraction: Used TShark to extract kerberos.cipher field
tshark can be used again to filter or just packet details:

<img width="1887" height="204" alt="Screenshot 2025-10-30 161436" src="https://github.com/user-attachments/assets/0fde6682-956d-4bf1-8bcc-bcc99662cf8f" />
Q3: 55616532b664cd0b50cda8d4ba469f

Password Cracked:
We can filter the info neede to crack kerberos AS_Rep as awe have all information
tshark -r traffic-1725627206938.pcap -Y "frame.number==4817" -T fields -e kerberos.cipher
Hash Format: $krb5asrep$23$larry.doe@directory.thm:[hash] for hashcat
running hashcat:
hashcat -a0 -m18200 kerb.hash /usr/share/wordlists/rockyou.txt
Q4: Password1!


After gaining access, the attacker used WinRM for command execution:

Service Used: Windows Remote Management (port 5985)
WinRM traffic is encypted and with research the script suggested by the github source can be used.
https://github.com/h4sh5/decrypt-winrm.git
Traffic Decryption: Used custom Python script with obtained password

Commands Executed:
python3 decrypt_winrm.py -p 'Password1!' ../traffic-1725627206938.pcap

The script works in a dedicated python environment.
Answers to qustions 5 and 6 can be found in the decrypted output text.

Q5: reg save HKLM\SYSTEM C:\SYSTEM,reg save HKLM\SAM C:\SAM
Q6: THM{Ya_G0t_R0aSt3d!}


