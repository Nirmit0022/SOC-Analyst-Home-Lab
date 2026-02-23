🚨 Incident Report: SSH Brute-Force Attack Simulation

1\. Executive Summary



On 05 February 2026, an SSH brute-force attack was simulated against the Ubuntu server (10.0.2.3) from an internal attacker machine (10.0.2.15).



The attack was detected through repeated authentication failures recorded in /var/log/auth.log.



Containment was successfully applied using UFW firewall rules to block the attacker’s IP address.



No unauthorized access was achieved.



2\. Environment Details



|Role		|System|IP Address|
|-|-|-|
|Attacker|Kali Linux|10.0.2.15|
|Victim|Ubuntu Server|10.0.2.3|
|Network		|VirtualBox NAT Network|DHCP Assigned|



3. Initial Reconnaissance



Nmap was used to identify open services on the target.



Command:



**nmap -p 22 10.0.2.3**



Result:



**PORT   STATE SERVICE**

**22/tcp open  ssh**



This confirmed that SSH was exposed and accessible.



4\. Attack Execution



Hydra was used to simulate a brute-force attack against the SSH service.



Command:



**hydra -l socuser -P rockyou.txt ssh://10.0.2.3 -t 4**



Hydra attempted multiple password combinations concurrently (4 threads).



5\. Detection Evidence



The attack was identified by analyzing /var/log/auth.log.



Observed log entries:



**Failed password for socuser from 10.0.2.15 port 43050 ssh2**

**Failed password for socuser from 10.0.2.15 port 43066 ssh2**

**Failed password for socuser from 10.0.2.15 port 43078 ssh2**



Additional entries showed:



**error: maximum authentication attempts exceeded**

**PAM service(sshd) ignoring max retries**



Indicators of compromise:



High-frequency failed login attempts



Same source IP (10.0.2.15)



Same target account (socuser)



Short time window (Feb 5 15:22:18–15:22:26)



6\. MITRE ATT\&CK Mapping



|Category|Mapping|
|-|-|
|Tactic|Credential Access|
|Technique|T1110 – Brute Force|
|Vector|Remote Services (SSH)|



7. Impact Assessment



No account compromise occurred.



However, if successful, potential impact included:



* Unauthorized system access



* Privilege escalation



* Lateral movement



* Persistence establishment



8\. Containment Actions



The attacker IP was blocked using UFW.



Command:



**sudo ufw deny from 10.0.2.15**



Firewall Status:



**Anywhere DENY 10.0.2.15**



After applying the rule:



* SSH access from Kali was blocked



* No further authentication attempts succeeded



9\. Lessons Learned



* Single failed login ≠ incident



* Pattern + frequency defines brute-force behavior



* Log monitoring is critical before relying on SIEM tools



* DHCP-assigned IPs require timeline-based investigation



* Detection must precede response



10\. Conclusion



This simulation demonstrated the full SOC workflow:



* Reconnaissance



* Attack attempt



* Log-based detection



* Incident classification



* Containment



The lab successfully replicated a realistic SSH brute-force scenario in a controlled environment.

