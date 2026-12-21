# Maximilian Hagl

I build security tools in Python and study cybersecurity and mathematics at Drury University. I’m president of the Cyber Defense Club and graduate in May 2027. I’m looking for a full-time security engineering or operations role starting that summer.

[Portfolio](https://maxhagl.github.io/) · [LinkedIn](https://www.linkedin.com/in/maximilian-hagl-drury) · [DEV](https://dev.to/maxhagl)

## Security engineering

- **[install-gate](https://github.com/MaxHagl/install-gate)** compares PyPI and npm releases. I use the diff to spot changes such as a new install script or a different publisher.
- **[Agent Sentry](https://github.com/MaxHagl/agent-sentry)** records policy decisions in SQLite. Shadow mode lets me review which commands a policy would block before I enable enforcement.
- **[Agentic Scanner](https://github.com/MaxHagl/agentic-scanner)** checks Python tool dependencies. An optional second pass compares what a tool claims to do with its code.

## Checking an AI agent’s work

For [S-001](https://github.com/MaxHagl/MaxHagl/blob/main/S001.md), I compared the agent’s reports with a separate record of what happened in the lab. The adapted model passed 108 of 120 runs across 40 cases. Breaking down that score showed that it missed one in six positive runs.

## Network monitoring

I used one Suricata capture for two Splunk investigations. First I [compared three ways to group 6,911 alerts](https://maxhagl.github.io/suricata.html). Then I [interrupted a replay of the capture](https://maxhagl.github.io/monitor.html) to check how quickly the monitor noticed and whether every record arrived after recovery.
