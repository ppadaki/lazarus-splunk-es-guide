# Task 5 · Splunk AI Assistant — Analyst Saviour

<nav class="scenario-tabs" aria-label="Splunk Enterprise Instant Demo tasks">
  <a href="../task-01-identify-the-finding-group/index.md">Task 1 · Identify the group</a>
  <a href="../task-02-start-the-investigation/index.md">Task 2 · Investigation</a>
  <a href="../task-03-exposure-analytics/index.md">Task 3 · Exposure analytics</a>
  <a href="../task-04-response-actions/index.md">Task 4 · Response actions</a>
  <a class="active" href="../task-05-splunk-ai-assistant/index.md">Task 5 · AI assistant</a>
</nav>

Splunk AI Assistant can help organize investigation context into a summary, risk objects, threat objects, contributing events, and a candidate timeline. In this demo, present it as an **analyst aid**: it can save time structuring information, while the analyst verifies the evidence.

**Step 5.1 — Ask for an evidence-linked summary.** In the assistant panel, ask it to summarize the open finding group and include its risk objects, threat objects, Intermediate findings, and event timeline.

![Example AI-assisted summary for a finding group](../../../assets/screenshots/step-06-ai-assistance/01-ai-assistant-summary.png)

Compare each named object, detection, and timestamp with the live record. Validate the timeline against Intermediate findings and correct any field, scope, or date mismatch before using the summary in a customer-facing discussion.

!!! warning "Verify AI output before using it"
    This example is from **ES-00832**, not the Navattic reference investigation **ES-00346**. The captured response includes an IP recommendation that does not match the scenario's stated attacker address. Do not copy an AI recommendation into a firewall or other response action without checking it against live evidence and the lab owner's instructions.

## Demo wrap-up

Summarize the sequence verified in the live Intermediate findings: DTrack executable activity, large ICMP traffic, suspicious process spawn, and the Slack-related DNS/network indicator. Use the timestamps shown in that record and distinguish observed evidence from interpretation.

[Back to the scenario overview](../../index.md)
