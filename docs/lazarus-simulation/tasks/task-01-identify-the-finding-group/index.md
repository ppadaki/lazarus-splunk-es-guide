# Task 1 · Identify the Finding Group

<nav class="scenario-tabs" aria-label="Splunk Enterprise Instant Demo tasks">
  <a class="active" href="../task-01-identify-the-finding-group/index.md">Task 1 · Identify the group</a>
  <a href="../task-02-start-the-investigation/index.md">Task 2 · Investigation</a>
  <a href="../task-03-exposure-analytics/index.md">Task 3 · Exposure analytics</a>
  <a href="../task-04-response-actions/index.md">Task 4 · Response actions</a>
  <a href="../task-05-splunk-ai-assistant/index.md">Task 5 · AI assistant</a>
</nav>

In this task, use Mission Control to find the Slate machine and open its finding group. Mission Control’s Analyst Queue gives analysts one place to review and manage findings and investigations.

## Identify the group in Mission Control

**Step 1.1 — Open Mission Control and the Analyst Queue.** Choose **Mission Control** in the Enterprise Security navigation. The Analyst Queue brings findings and investigations together for triage. Set the time range and queue view to match the lab session.

![Mission Control analyst queue with finding groups](../../../assets/screenshots/step-01-mission-control/01-analyst-queue.png)

The queue lists findings and finding groups with fields such as title, entity, finding counts, urgency, status, and owner.

**Step 1.2 — Filter for the Slate finding group.** We are interested in the Slate machine, so use the queue filters: select **View filters**, choose the **ID** filter, and enter **ES-00832**. Check that the result is the finding group for the Slate endpoint.

![Finding group row selected in the queue](../../../assets/screenshots/step-01-mission-control/02-finding-group-row.png)

The matching row shows the finding group ID and its entity. Confirm the displayed ID is **ES-00832** before opening the group.

**Step 1.3 — Review the finding group panel.** Click the finding group name. An analytics panel opens on the right with details about the group. Review the owner, status, urgency, and disposition. You can assign the group to an analyst or assign it to yourself, and update the triage fields as appropriate for the lab. When ready, click **View investigation** to open the full record and see more details.

![Finding group side panel with the View investigation action](../../../assets/screenshots/step-01-mission-control/03-open-investigation.png)

The full investigation view provides the group overview and supporting findings for the next task.

## Review the finding group overview

**Step 1.4 — Confirm the group context.** Open **Overview** and note the entity, finding-group title, urgency, status, owner, and finding counts. You will review the Intermediate findings timeline in Task 2.

![Finding group overview for the Slate endpoint](../../../assets/screenshots/step-02-finding-group/01-finding-group-overview.png)

The overview summarizes the scope of correlated activity. The counts help explain why the group was created; they do not by themselves establish that the endpoint is compromised. Values and timestamps belong to the captured record and can differ in the live session.

**Presenter cue:** explain that a finding group correlates multiple signals around an entity. Use it as an investigation starting point, then validate the underlying evidence.

!!! tip "Confirm the record"
    Check the finding group ID, owner, and details in the live session before proceeding.

[Next: Task 2 · Start the Investigation](../task-02-start-the-investigation/index.md)
