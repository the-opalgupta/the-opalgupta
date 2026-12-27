<picture>
  <source media="(prefers-color-scheme: light)" srcset="./console-light.svg">
  <img src="./console.svg" width="100%" alt="Opal Gupta’s SOC Console — Blue Team, SOC and DFIR">
</picture>

### `$ whoami`

I’m Opal. I read logs the way others read gossip.  
I build blue-team tools and test detections in my Windows lab.  
My favourite part of DFIR is figuring out what happened *between* two alerts.

## Case files

### `CASE-001` [ThreatLens](https://github.com/the-opalgupta/Threat-Lens) · Phishing triage

**Threat**　The sender looks familiar, but replies go to a different domain.  
**Response**　ThreatLens checks headers and attachments, extracts URLs and queries VirusTotal. It combines the findings into a phishing score.

<img src="./verdict.gif" width="100%" alt="Illustrative ThreatLens verdict for a sample email — 85/100, high confidence phishing">

### `CASE-002` [Blue Watch](https://github.com/the-opalgupta/Blue-Watch) · Log correlation

**Threat**　A web scan and a series of failed SSH logins appear in separate logs. Did anyone get in?  
**Response**　I linked Apache and authentication events by IP and account. YAML rules flag event sequences, map them to MITRE ATT&CK and generate a threat-scored incident report.

### `CASE-003` [Glasshouse](https://github.com/the-opalgupta/Glass-House) · Endpoint detection　`ACTIVE`

**Threat**　Which actions on a Windows host leave enough evidence to trigger an alert?  
**Response**　I ran five Atomic Red Team tests and one network brute-force simulation, then wrote up each result.

```mermaid
flowchart LR
  A[Attack simulation] --> B[Windows + Sysmon logs] --> C[Wazuh alert]
```

## Detection coverage · MITRE ATT&CK

<img src="./coverage.svg" width="100%" alt="Glasshouse detected PowerShell, brute force, RunOnce persistence and file discovery. SAM export produced a generic alert. Defender blocked process injection.">

**The interesting miss**　Wazuh flagged the registry export, but my custom rule for SAM credential dumping stayed silent. [Read the debugging notes](https://github.com/the-opalgupta/Glass-House/blob/main/Detection-Rules/custom-rule-sam-export.md) · [All six test results](https://github.com/the-opalgupta/Glass-House#attack-simulations)

## Arsenal

| Task | Tools |
| --- | --- |
| Detect | Wazuh · Sysmon · Blue Watch |
| Investigate | Python · VirusTotal · ThreatLens |
| Simulate | Atomic Red Team · Kali Linux |

## Now investigating · DFIR

How do you prove a file stayed intact as it passed between investigators? In [Evidence Vault](https://github.com/the-opalgupta/Evidence-Vault), I track each handoff and compare the file’s digital fingerprint with the original.

<details>
<summary>🔒 Classified · Open at your own risk</summary>

My favourite plot twist in Blue Watch? One person in the logs is just trying to get through a normal workday. Look for `luna`.

`ZmxhZ3tsb2dzX292ZXJfbHVja30=`

</details>

<br>

<img src="./hunt.svg" width="100%" alt="Threat hunting in progress">
