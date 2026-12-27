<img src="./terminal.svg" width="100%" alt="Opal Gupta (@the-opalgupta) — Detection engineering, SOC and DFIR. Logs over luck.">

## `~/lab`  Security projects

I like the moment when two ordinary log entries start to tell a story. A string of failed SSH logins is noisy. A successful login from the same IP a minute later is where I start digging.

<table>
<tr>
<td width="50%" valign="top">

### [Glasshouse ↗](https://github.com/the-opalgupta/Glass-House)

`Wazuh` `Sysmon` `MITRE ATT&CK`

I ran six attack simulations against a Windows endpoint and documented what each security control caught.

</td>
<td width="50%" valign="top">

### [Blue Watch ↗](https://github.com/the-opalgupta/Blue-Watch)

`Python` `Apache` `SSH`

A mini SIEM that follows one IP from web reconnaissance to privilege escalation and builds an incident report.

</td>
</tr>
<tr>
<td valign="top">

### [ThreatLens ↗](https://github.com/the-opalgupta/Threat-Lens)

`Python` `VirusTotal`

A phishing analyser that checks sender mismatches, attachments and suspicious links, then scores the email from 0 to 100.

</td>
<td valign="top">

### [Evidence Vault ↗](https://github.com/the-opalgupta/Evidence-Vault)

`DFIR` `Chain of custody`

Who has the file, and has it changed? Evidence Vault records each handoff and checks the file’s digital fingerprint.

</td>
</tr>
</table>

## `~/lab/notes`  From the incident reports

> **One lab, two very different outcomes.** In my RunOnce test, both Sysmon and Wazuh picked up the registry change. When I tested process injection, Windows Defender blocked it before execution.
>
> [Read the Glasshouse test results →](https://github.com/the-opalgupta/Glass-House#attack-simulations)
