# Step 2 · Finding Group Overview

<nav class="scenario-tabs" aria-label="Lazarus scenario steps">
  <a href="../step-01-mission-control/index.md">1 · Mission Control</a>
  <a class="active" href="../step-02-finding-group-overview/index.md">2 · Finding group</a>
  <a href="../step-03-start-the-investigation/index.md">3 · Investigation</a>
  <a href="../step-04-exposure-analytics/index.md">4 · Exposure</a>
  <a href="../step-05-response-actions/index.md">5 · Response</a>
  <a href="../step-06-splunk-ai-assistance/index.md">6 · AI assistance</a>
</nav>

Review the finding group before following individual detections. Confirm the primary entity, finding count, intermediate finding count, urgency, status, and owner. This keeps the investigation grounded in the record currently open.

1. Open **Overview**.
2. Read the entity and finding-group title.
3. Note the count of included findings and intermediate findings.
4. Expand **Intermediate findings** to reveal the timeline and supporting entries.

The capture below is an overview example for Slate. Counts and timestamps belong to that captured record and can differ in a new session.

![Finding group overview for the Slate endpoint](../../../assets/screenshots/step-02-finding-group/01-finding-group-overview.png)

**Presenter cue:** explain that a finding group correlates multiple signals around an entity. The grouping is a starting point for investigation, not a verdict that the endpoint is compromised.

[Next: Step 3 · Start the Investigation](../step-03-start-the-investigation/index.md)
