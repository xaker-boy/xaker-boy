<h1 align="center">Hi, I’m Biloliddin 👋</h1>
<p align="center"><strong>Security monitoring · Incident response · Cloud infrastructure</strong></p>
<p align="center">
  <a href="https://github.com/xaker-boy/Cloud-SOC-Automation-Lab">SOC lab</a> ·
  <a href="https://github.com/xaker-boy/Cloud-SOC-Automation-Lab/blob/main/incident-reports/ssh.md">Case study</a> ·
  <a href="https://github.com/xaker-boy/Cloud-SOC-Automation-Lab/blob/main/README_UZ.md">O‘zbekcha</a>
</p>

I’m a student interested in how defenders can tell whether an automated response actually worked. I build Linux labs and document my experiments in English and Uzbek.

## Cloud SOC Automation Lab

**Can I block repeated SSH attempts and still manage the server from the same network?**

For my graduation project, I built a three-server lab across Oracle Cloud and Google Cloud. My test client and admin workstation shared a public IP, so I opened a separate management tunnel before running the test.

| What I tested | What I observed |
| --- | --- |
| Detection | Wazuh grouped **8 SSH attempts over 22 seconds** into one alert. |
| Containment | I verified the firewall rule on the host. The test client timed out while my admin session stayed connected. |
| Recovery | After the **5-minute block**, SSH responded again and rejected the invalid login. |

I reviewed the alert in TheHive and requested a GeoIP report from Cortex. The most useful evidence came from comparing the firewall state with what the client saw.

[Explore the architecture](https://github.com/xaker-boy/Cloud-SOC-Automation-Lab/blob/main/docs/lab.md) · [Try the offline Python demo](https://github.com/xaker-boy/Cloud-SOC-Automation-Lab/blob/main/integrations/preview.py) · [Read the operations notes](https://github.com/xaker-boy/Cloud-SOC-Automation-Lab/blob/main/docs/operations.md)

### Tools I use

<img alt="Linux" src="https://raw.githubusercontent.com/github/explore/main/topics/linux/linux.png" width="36" height="36"> &nbsp; <img alt="Python" src="https://raw.githubusercontent.com/github/explore/main/topics/python/python.png" width="36" height="36"> &nbsp; <img alt="Docker" src="https://raw.githubusercontent.com/github/explore/main/topics/docker/docker.png" width="36" height="36">

Linux for endpoint monitoring, Python for alert processing, and Docker Compose for running TheHive and Cortex.
