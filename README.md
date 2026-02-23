🛡️ SOC Analyst Home Lab – Attack Detection \& Incident Response

📌 Project Overview



This project demonstrates a full SOC workflow by simulating and detecting an SSH brute-force attack in a controlled virtual lab environment.



Rather than focusing only on tools, the lab emphasizes:



* Log-based detection



* Pattern recognition



* Incident classification



* Response and containment



🏗️ Lab Architecture



* Attacker: Kali Linux (10.0.2.15)



* Victim: Ubuntu Server (10.0.2.3)



* Network: VirtualBox NAT Network (DHCP)



The lab is isolated while allowing controlled east-west traffic for realistic attack simulation.



🔍 Tools Used



* Nmap (reconnaissance)



* Hydra (brute-force simulation)



* OpenSSH Server



* UFW (firewall containment)



* Linux auth.log analysis



🚨 Attack Scenario



* SSH port discovery via Nmap



* Password brute-force attempt using Hydra



* High-frequency authentication failures recorded



* Attack classified as brute-force



* Attacker IP blocked via firewall



🧠 Detection Methodology



The primary detection source was:



/var/log/auth.log



Repeated entries such as:



Failed password for socuser from 10.0.2.15



were used to identify brute-force behavior.



Detection relied on:



* Source IP consistency



* Account targeting



* Failure frequency



* Time correlation



🎯 MITRE ATT\&CK Mapping



* T1110 – Brute Force



* Credential Access



* Remote Services



🛑 Containment Strategy



The attacker IP was blocked using UFW:



sudo ufw deny from 10.0.2.15



Access was successfully denied after rule enforcement.



📚 Key Learning Outcomes



* Importance of baseline authentication logs



* Difference between normal failure and brute-force behavior



* Log-based analysis before SIEM integration



* Timeline-driven investigation



* Practical SOC detection and response workflow



🔮 Future Enhancements



* Integrate Wazuh SIEM for automated alerting



* Implement Fail2Ban



* Enforce SSH key-based authentication



* Create detection rules for brute-force thresholds
