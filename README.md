# Maximilian Hagl

I study cybersecurity and mathematics at Drury University in Springfield, Missouri, where I serve as president of the Cyber Defense Club. I’m graduating in May 2027 and looking for a full-time role in security operations or security engineering.

[Portfolio](https://maxhagl.github.io/) · [LinkedIn](https://www.linkedin.com/in/maximilian-hagl-drury) · [DEV](https://dev.to/maxhagl)

## A day of honeypot logs, two Splunk investigations

**[Two alerts at the same millisecond](https://maxhagl.github.io/suricata.html)**

Only two of 6,911 Suricata alerts had severity 1. The records matched in 26 of 27 fields. I tested three ways to group alerts and found that grouping by timestamp alone would mix different network conversations at 79 distinct timestamps.

**[When the feed went quiet](https://maxhagl.github.io/monitor.html)**

I replayed the same capture through a Splunk file input and paused at 81,000 records. My monitor flagged a 16-second gap. After resuming the replay, I checked all 165,197 sequence numbers for gaps and duplicates.

## Tools I’ve built

- [IOC pipeline](https://github.com/MaxHagl/IOC-pipeline) groups Suricata and Zeek events into cases for review.
- [install-gate](https://github.com/MaxHagl/install-gate) compares PyPI and npm releases to flag changes such as a new install script.
- [Agent Sentry](https://github.com/MaxHagl/agent-sentry) records which coding agent actions a local policy would flag in shadow mode.

## Research

In [S-001](https://github.com/MaxHagl/MaxHagl/blob/main/S001.md), I compared an AI agent’s reports with independent lab records. The agent passed 108 of 120 runs. All 12 misses came from the 72 runs where there was something to detect.
