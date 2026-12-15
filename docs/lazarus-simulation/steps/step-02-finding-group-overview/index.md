# Step 2 · Finding Group Overview

<nav class="scenario-tabs" aria-label="Lazarus scenario steps">
  <a href="../step-01-mission-control/index.md">1 · Mission Control</a>
  <a class="active" href="../step-02-finding-group-overview/index.md">2 · Finding group</a>
  <a href="../step-03-start-the-investigation/index.md">3 · Investigation</a>
  <a href="../step-04-exposure-analytics/index.md">4 · Exposure</a>
  <a href="../step-05-response-actions/index.md">5 · Response</a>
  <a href="../step-06-splunk-ai-assistance/index.md">6 · AI assistance</a>
</nav>

Review the finding group before following individual detections. Start by confirming the primary entity and record ID, then inspect the included findings and intermediate findings that contributed to the group.

**Step 2.1 — Review the group overview.** Open **Overview** and note the entity, finding-group title, urgency, status, owner, and finding counts. Expand **Intermediate findings** to reveal the associated timeline and supporting entries.

![Finding group overview for the Slate endpoint](../../../assets/screenshots/step-02-finding-group/01-finding-group-overview.png)

The overview provides context for why the group exists and how much activity is associated with it. Finding and intermediate-finding counts summarize correlated activity; they do not by themselves establish that the endpoint is compromised. This capture is an example for Slate, and its counts and timestamps can differ from the live record.

**Presenter cue:** explain that a finding group correlates multiple signals around an entity. Treat the group as an investigation starting point, then validate the underlying evidence.

[Next: Step 3 · Start the Investigation](../step-03-start-the-investigation/index.md)
