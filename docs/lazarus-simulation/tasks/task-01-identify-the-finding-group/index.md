# Task 1 · Identify the Finding Group

<nav class="scenario-tabs" aria-label="Lazarus Simulation">
  <a class="active" href="../task-01-identify-the-finding-group/index.md">Task 1 · Identify the finding group</a>
  <a href="../task-02-start-the-investigation/index.md">Task 2 · Investigation</a>
  <a href="../task-03-exposure-analytics/index.md">Task 3 · Exposure analytics</a>
  <a href="../task-04-response-actions/index.md">Task 4 · Response actions</a>
  <a href="../task-05-splunk-ai-assistant/index.md">Task 5 · AI assistant</a>
</nav>

In this task, use Mission Control to find the Slate machine and open its finding group. Mission Control's Analyst Queue brings findings and investigations together for triage.

## Identify the group in Mission Control

**Step 1 — Mission Control and Analyst Queue.**

**Analyst queue** in **Mission Control** automatically loads when we select the Enterprise Security navigation. The Analyst Queue gives analysts one place to review and manage findings and investigations. Set the time range and queue view to match the lab session.

![Mission Control analyst queue with finding groups](../../../assets/screenshots/step-01-mission-control/01-analyst-queue.png)

The queue lists findings and finding groups with fields such as title, entity, finding counts, urgency, status, and owner.

**Step 2 — Find the affected asset.** We are interested in the Slate machine. Select **+ Filters**, choose the **ID** filter, enter **ES-00832**, and click **Apply**. Confirm the result is the finding group for the Slate endpoint.

![Finding group row selected in the queue](../../../assets/screenshots/step-01-mission-control/02-finding-group-row.png)

The matching row shows the finding group ID and its entity. Confirm the ID is **ES-00832** before opening the group.

**Step 3 — Review the finding group.** Click the finding group name. An analytics panel opens on the right with details about the group. Review the owner, status, urgency, and disposition. You can assign the group to an analyst or assign it to yourself. Review the finding metadata, including its MITRE ATT&CK details. When ready, click **View investigation** to open the full record.

![Finding group side panel with the View investigation action](../../../assets/screenshots/step-01-mission-control/03-open-investigation.png)

The full investigation view provides the group overview and supporting findings for the next task.

**Step 4 — Review the MITRE ATT&CK map.** In **Overview**, scroll to the MITRE ATT&CK map. It groups detection activity by tactic and highlights techniques associated with detections for the entity. Use it as a summary of mapped activity, then inspect the underlying findings for evidence.

![Finding group overview and MITRE ATT&CK map for the Slate endpoint](../../../assets/screenshots/step-02-finding-group/01-finding-group-overview.png)

In this capture, the map shows **16 detections** overall and **0 detections in the selected time range**. It also warns that results may be incomplete because the search hit its time limit. Check the time-range controls and treat the map as a high-level summary; it does not by itself prove that each mapped technique was successfully performed.

!!! tip "Confirm the record"
    Finding group details may vary by lab session. Check the ID and current details in the live queue.

[Next: Task 2 · Start the Investigation](../task-02-start-the-investigation/index.md)
