![CyberShield X • Windows security monitoring](cybershield-banner.jpg)

**Portfolio · v6.0** &nbsp; / &nbsp; [Shuvo Roy](https://github.com/shuvoroy-dev) &nbsp; / &nbsp; Windows · Python · Flask · SQLite

I built CyberShield X to investigate alerts on a single Windows computer. The console connects file changes and Windows events with an incident timeline so I can record what I checked and why I closed a case.

**[View the 32-second console tour](console-tour.mp4)** · [Investigation](#investigating-a-deleted-file) · [Gallery](#console-gallery) · [Architecture](#system-architecture)

This portfolio contains screenshots, a silent walkthrough and a lab case study. I keep the application source private. All screens show sample data.

## Investigating a deleted file

I renamed a test file and then deleted it. The alert reported one deletion without a filename. To find out which file disappeared, I compared the alert with the file monitor's change history.

| Question | Evidence |
| --- | --- |
| What changed? | The file monitor recorded the deletion of `TestFolder/renamed.txt`. |
| Did it match the alert? | The deletion and notification timestamps agreed to the second in UTC. |
| What justified closure? | I had performed the deletion as part of the lab exercise. I linked the alert to a case and saved my investigation note. |

The timestamps helped identify the file. The planned test explained the deletion. In a real investigation I would check authorization separately, which is why the console records **severity** and **verdict** as separate fields.

## Console gallery

![Dashboard showing one resolved suspicious URL case](incidents.png)

*This separate example shows a resolved URL case. It remains in the creation chart after closure.*

| Process activity | Firewall profiles |
| --- | --- |
| [![Process monitor sorted by memory](processes.png)](processes.png) | [![Active firewall profiles in a test fixture](firewall.png)](firewall.png) |
| The top process uses 1 GiB. Resource use alone cannot establish malicious behavior. | Two profiles are active. Reviewing only the Private profile would miss the disabled Public firewall in this example. |

<details>
<summary>USB history · Why two connections can mean one device</summary>

![USB test drive connected twice with a disconnect between events](usb.png)

The same test drive appears before and after a disconnect. Counting events and counting devices answer different questions.

</details>

## System architecture

```mermaid
flowchart TD
  W[Windows events and file changes] --> D[Detection rules]
  D --> A[Alerts]
  A -->|Analyst review| I[Incident timeline]
  A --> S[(Local SQLite stores)]
  I --> S
  S <--> F[Flask application]
  F <-->|Loopback| B[Browser dashboard]
  F -->|Optional indicator lookup| V[VirusTotal]
```

The dashboard also shows process activity, USB history, startup changes, network connections and read-only Defender and Firewall summaries. Log permissions can limit visibility, and polling can miss short-lived changes. Optional VirusTotal lookups send the selected indicator to an external service.

## How I tested it

- **Clean installation.** Installed dependencies in a fresh virtual environment and exercised sign-in, protected routes, report generation and sign-out.
- **File monitoring.** Tested creation, same-size edits, renames, deletion and an unchanged scan.
- **Database recovery.** Forced a restore failure on a temporary copy and confirmed that rollback preserved all three core tables.

[GitHub profile](https://github.com/shuvoroy-dev) · [Rights and third-party credits](NOTICE.txt)
