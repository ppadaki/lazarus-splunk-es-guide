# Step 6 · Splunk AI Assistance

<nav class="scenario-tabs" aria-label="Lazarus scenario steps">
  <a href="../step-01-mission-control/index.md">1 · Mission Control</a>
  <a href="../step-02-finding-group-overview/index.md">2 · Finding group</a>
  <a href="../step-03-start-the-investigation/index.md">3 · Investigation</a>
  <a href="../step-04-exposure-analytics/index.md">4 · Exposure</a>
  <a href="../step-05-response-actions/index.md">5 · Response</a>
  <a class="active" href="../step-06-splunk-ai-assistance/index.md">6 · AI assistance</a>
</nav>

Splunk AI Assistance can help organize investigation context into a summary, risk objects, threat objects, contributing events, and a candidate timeline. Treat the response as a draft to verify against the finding group and its **Intermediate findings**.

**Step 6.1 — Ask for an evidence-linked summary.** In the assistant panel, ask it to summarize the open finding group and include the risk objects, threat objects, Intermediate findings, and event timeline.

![Example AI-assisted summary for a finding group](../../../assets/screenshots/step-06-ai-assistance/01-ai-assistant-summary.png)

The capture illustrates an AI-generated investigation summary. Compare each named object, detection, and timestamp with the live record. In particular, validate the timeline against Intermediate findings and correct any field, scope, or date mismatch before using it in a customer-facing discussion.

!!! warning "Verify AI output before using it"
    This example is from **ES-00832**, not the Navattic reference investigation **ES-00346**. The captured response includes an IP recommendation that does not match the scenario's stated attacker address. Do not copy an AI recommendation into a firewall or other response action without checking it against live evidence and the lab owner's instructions.

## Wrap-up

Close by restating the sequence you verified in the live Intermediate findings: DTrack executable activity, large ICMP traffic, suspicious process spawn, and the Slack-related DNS/network indicator. Use the timestamps shown in that record, and distinguish observed evidence from interpretation.

[Back to the Lazarus scenario overview](../../index.md)
