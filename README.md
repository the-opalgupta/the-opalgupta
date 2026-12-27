<img src="./radar.svg" width="100%" alt="Opal Gupta — Blue Team | Detection engineering, SOC and DFIR">

I build tools for investigating suspicious activity. My projects start with questions like *Did those failed SSH logins end in a successful session?* and *What did the endpoint record before the alert fired?*

## Featured lab · [Glasshouse](https://github.com/the-opalgupta/Glass-House)

I ran six attack simulations against a Windows endpoint and wrote an incident report for each. I used Sysmon and Wazuh to trace what happened and mapped the results to MITRE ATT&CK.

> **What caught the attack?** In the RunOnce persistence test, both Sysmon and Wazuh flagged the registry change. In the process injection test, Windows Defender blocked the attempt before the code ran.

[Explore the six simulations and results →](https://github.com/the-opalgupta/Glass-House#attack-simulations)

## Security tools

| Project | What it does |
| :--- | :--- |
| [**Blue Watch**](https://github.com/the-opalgupta/Blue-Watch) | Correlates Apache and SSH logs in Python to trace a simulated intrusion from web reconnaissance to privilege escalation. Generates a scored incident report. |
| [**ThreatLens**](https://github.com/the-opalgupta/Threat-Lens) | Checks email headers, attachments and URLs for phishing indicators. Combines those findings with VirusTotal results into a score from 0 to 100. |
| [**Evidence Vault**](https://github.com/the-opalgupta/Evidence-Vault) | Tracks who holds each evidence file and checks its digital fingerprint for changes after collection. |
