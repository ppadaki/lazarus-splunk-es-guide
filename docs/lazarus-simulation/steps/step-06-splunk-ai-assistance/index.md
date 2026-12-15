# Step 6 · Splunk AI Assistance

<nav class="scenario-tabs" aria-label="Lazarus scenario steps">
  <a href="../step-01-mission-control/index.md">1 · Mission Control</a>
  <a href="../step-02-finding-group-overview/index.md">2 · Finding group</a>
  <a href="../step-03-start-the-investigation/index.md">3 · Investigation</a>
  <a href="../step-04-exposure-analytics/index.md">4 · Exposure</a>
  <a href="../step-05-response-actions/index.md">5 · Response</a>
  <a class="active" href="../step-06-splunk-ai-assistance/index.md">6 · AI assistance</a>
</nav>

Splunk AI Assistance can help organize the investigation context into a summary, risk objects, threat objects, contributing events, and a candidate timeline.

1. Ask for a summary of the open finding group and explicitly request Intermediate findings and timestamps.
2. Compare each named object and timestamp with the finding group and its Intermediate findings.
3. Correct any mismatch before using the summary in a customer-facing explanation.

![Example AI-assisted summary for a finding group](../../../assets/screenshots/step-06-ai-assistance/01-ai-assistant-summary.png)

!!! warning "Treat AI output as a lead to verify"
    The captured response is an AI-generated example from **ES-00832**, not a verified report for ES-00346. It contains an IP recommendation that does not match the scenario's stated attacker address. Do not copy an AI recommendation into a firewall or other response action without checking it against live evidence and the lab owner's instructions.

## Wrap-up

Close by restating the timeline you verified from Intermediate findings: the DTrack executable activity, large ICMP traffic, suspicious process spawn, and Slack-related DNS/C2 indicator. Separate observed evidence from interpretation.

[Back to the Lazarus scenario overview](../../index.md)
