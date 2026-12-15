# Step 4 · Exposure Analytics

<nav class="scenario-tabs" aria-label="Lazarus scenario steps">
  <a href="../step-01-mission-control/index.md">1 · Mission Control</a>
  <a href="../step-02-finding-group-overview/index.md">2 · Finding group</a>
  <a href="../step-03-start-the-investigation/index.md">3 · Investigation</a>
  <a class="active" href="../step-04-exposure-analytics/index.md">4 · Exposure</a>
  <a href="../step-05-response-actions/index.md">5 · Response</a>
  <a href="../step-06-splunk-ai-assistance/index.md">6 · AI assistance</a>
</nav>

Entity Analysis broadens the view from one finding to the endpoint's recent detection activity and relationships. Use it to add context, then return to **Intermediate findings** when you need to establish the event sequence.

**Step 4.1 — Open the Slate entity overview.** Follow the entity link from the investigation and review the entity type, score, connected users/assets, and selected time window.

![Entity Analysis overview for Slate](../../../assets/screenshots/step-04-exposure-analytics/01-entity-analysis.png)

The overview places the Slate endpoint in its wider entity context. The score and connected-entity counts are snapshots; confirm the live time range and values before drawing conclusions.

**Step 4.2 — Review findings associated with the entity.** Select the **Findings** view and scan the detections listed for the selected entity and time range.

![Entity Analysis findings view](../../../assets/screenshots/step-04-exposure-analytics/02-entity-analysis-findings.png)

This view helps connect an entity to detections across the selected period. Use it to identify areas for follow-up, not as a replacement for opening each finding or reading its Intermediate findings evidence.

**Step 4.3 — Compare detection activity.** Review the detection names, contribution, counts, and first/last-seen fields shown in the activity table.

![Detection activity and first/last seen context](../../../assets/screenshots/step-04-exposure-analytics/03-detection-activity.png)

First-seen and last-seen values describe the displayed time window. They can help prioritize investigation, but they do not necessarily represent the first or last event in the full environment.

**Step 4.4 — Use the MITRE ATT&CK heatmap as a summary.** Review the techniques and tactics represented in the heatmap, then return to the finding group for event-level evidence.

![MITRE ATT&CK heatmap for the entity](../../../assets/screenshots/step-04-exposure-analytics/04-mitre-heatmap.png)

The heatmap summarizes mapped detection activity across the selected period. It can orient the discussion around observed behavior categories; it does not prove that every mapped technique occurred in the same chain.

These captures show a broader seven-day entity view. Their displayed dates and counts are not a substitute for the finding group's Intermediate findings timeline.

[Next: Step 5 · Response Actions](../step-05-response-actions/index.md)
