# Task 1 · Identify the Finding Group

<nav class="scenario-tabs" aria-label="Splunk Enterprise Instant Demo tasks">
  <a class="active" href="../task-01-identify-the-finding-group/index.md">Task 1 · Identify the group</a>
  <a href="../task-02-start-the-investigation/index.md">Task 2 · Investigation</a>
  <a href="../task-03-exposure-analytics/index.md">Task 3 · Exposure analytics</a>
  <a href="../task-04-response-actions/index.md">Task 4 · Response actions</a>
  <a href="../task-05-splunk-ai-assistant/index.md">Task 5 · AI assistant</a>
</nav>

In this task, use Mission Control to identify and open the Slate finding group, then investigate its contributing activity. Keep the **Intermediate findings** panel as your primary evidence view for comparing event timestamps.

## Identify the group in Mission Control

**Step 1.1 — Open the analyst queue.** Choose **Mission Control** in the Enterprise Security navigation. Set the time range and queue view to match the lab session.

![Mission Control analyst queue with finding groups](../../../assets/screenshots/step-01-mission-control/01-analyst-queue.png)

The queue lists findings and finding groups with fields such as title, entity, finding counts, urgency, status, and owner. Use the Slate endpoint name to locate the relevant group; counts and ordering can vary with the selected time range.

**Step 1.2 — Identify the Slate finding group.** Find the row associated with **slate-win10.traceableactions.com** and inspect its title and ID before opening it.

![Finding group row selected in the queue](../../../assets/screenshots/step-01-mission-control/02-finding-group-row.png)

This selected row is an example of a grouped investigation for Slate. Check the ID in your own session: the captures here include **ES-00832**, while the Navattic reference investigation is **ES-00346**. These are different records, so verify the live record's metadata and evidence.

**Step 1.3 — Open the investigation record.** Use the row's action or side panel to select **View investigation**.

![Finding group side panel with the View investigation action](../../../assets/screenshots/step-01-mission-control/03-open-investigation.png)

This opens the investigation view, where you can review the group's overview, findings, and Intermediate findings.

## Review the finding group overview

**Step 1.4 — Confirm the group context.** Open **Overview** and note the entity, finding-group title, urgency, status, owner, and finding counts. Expand **Intermediate findings** to reveal the associated timeline and supporting entries.

![Finding group overview for the Slate endpoint](../../../assets/screenshots/step-02-finding-group/01-finding-group-overview.png)

The overview summarizes the scope of correlated activity. The counts help explain why the group was created; they do not by themselves establish that the endpoint is compromised. Values and timestamps belong to the captured record and can differ in the live session.

**Presenter cue:** explain that a finding group correlates multiple signals around an entity. Use it as an investigation starting point, then validate the underlying evidence.

!!! warning "Verify the record before presenting"
    The captures include **ES-00832**, while the Navattic reference investigation is **ES-00346**. These are different records. Confirm the live record's ID, owner, and details before proceeding.

[Next: Task 2 · Start the Investigation](../task-02-start-the-investigation/index.md)
