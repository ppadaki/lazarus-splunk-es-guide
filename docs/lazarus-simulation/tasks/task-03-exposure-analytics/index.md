# Task 3 · Exposure Analytics

<nav class="scenario-tabs" aria-label="Splunk Enterprise Instant Demo tasks">
  <a href="../task-01-identify-the-finding-group/index.md">Task 1 · Identify the group</a>
  <a href="../task-02-start-the-investigation/index.md">Task 2 · Investigation</a>
  <a class="active" href="../task-03-exposure-analytics/index.md">Task 3 · Exposure analytics</a>
  <a href="../task-04-response-actions/index.md">Task 4 · Response actions</a>
  <a href="../task-05-splunk-ai-assistant/index.md">Task 5 · AI assistant</a>
</nav>

Use Entity Analysis to broaden the view from one finding to the endpoint's recent detection activity and relationships. This task adds context; use **Intermediate findings** from Task 2 when you need to establish the event sequence.

**Step 3.1 — Open the Slate entity overview.** Follow the entity link from the investigation and review the entity type, score, connected users/assets, and selected time window.

![Entity Analysis overview for Slate](../../../assets/screenshots/step-04-exposure-analytics/01-entity-analysis.png)

The overview places the Slate endpoint in its wider entity context. The score and connected-entity counts are snapshots; confirm the live time range and values before drawing conclusions.

**Step 3.2 — Review findings associated with the entity.** Select the **Findings** view and scan the detections listed for the selected entity and time range.

![Entity Analysis findings view](../../../assets/screenshots/step-04-exposure-analytics/02-entity-analysis-findings.png)

This view helps connect an entity to detections across the selected period. Use it to identify areas for follow-up, then inspect the individual findings and their Intermediate findings evidence.

**Step 3.3 — Compare detection activity.** Review the detection names, contribution, counts, and first/last-seen fields shown in the activity table.

![Detection activity and first/last seen context](../../../assets/screenshots/step-04-exposure-analytics/03-detection-activity.png)

First-seen and last-seen values describe the displayed time window. They may not represent the first or last event in the full environment.

**Step 3.4 — Review the MITRE ATT&CK heatmap.** Use the heatmap to orient the discussion around mapped behavior categories, then return to the finding group for event-level evidence.

![MITRE ATT&CK heatmap for the entity](../../../assets/screenshots/step-04-exposure-analytics/04-mitre-heatmap.png)

The heatmap summarizes mapped detection activity across the selected period. It does not establish that every mapped technique occurred in the same chain. These captures show a broader seven-day view; their displayed dates and counts are not a substitute for the Intermediate findings timeline.

[Next: Task 4 · Response Actions](../task-04-response-actions/index.md)
