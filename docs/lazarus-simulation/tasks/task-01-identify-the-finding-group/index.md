# Task 1 · Identify the Finding Group

<nav class="scenario-tabs" aria-label="Splunk Enterprise Instant Demo tasks">
  <a class="active" href="../task-01-identify-the-finding-group/index.md">Task 1 · Identify the group</a>
  <a href="../task-02-exposure-analytics/index.md">Task 2 · Exposure analytics</a>
  <a href="../task-03-response-actions/index.md">Task 3 · Response actions</a>
  <a href="../task-04-splunk-ai-assistant/index.md">Task 4 · AI assistant</a>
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

## Follow the Intermediate findings timeline

Use **Intermediate findings** as the primary evidence view. Follow the chronology displayed in the live group and open relevant rows to compare timestamps, detection names, entities, threat objects, and descriptions.

**Step 1.5 — Scan the timeline for the four scenario signals.** Locate the DTrack executable, large ICMP traffic, suspicious process-spawn, and Slack-related DNS/network entries. Record each timestamp from the current finding group before describing their order.

![Intermediate findings timeline and evidence table](../../../assets/screenshots/step-03-investigation/01-intermediate-findings.png)

The screenshot demonstrates where the intermediate findings and event context are displayed. Use the live panel—not screenshot filenames or a different record—to determine dates and ordering.

**Step 1.6 — Inspect the DTrack executable activity.** Locate **7zFM.dtrack.exe** in Intermediate findings and open its entry to review its displayed time and details.

![DTrack executable activity finding detail](../../../assets/screenshots/step-03-investigation/03-dtrack-finding-detail.png)

The detail capture illustrates executable/module activity associated with the DTrack filename. Confirm the timestamp and any path or process fields in the live record.

**Step 1.7 — View the automatic DTrack drilldown (optional).** If you open the finding's drilldown link, Splunk may populate a Search view automatically.

![Search view automatically opened from the DTrack drilldown](../../../assets/screenshots/step-03-investigation/02-automatic-dtrack-drilldown.png)

This is an automatically populated supporting view; no search needs to be entered for this walkthrough. Its query, time range, and results belong to the captured example. Return to Intermediate findings to continue the event timeline.

**Step 1.8 — Inspect the large ICMP traffic entry.** Find **Large ICMP traffic** in Intermediate findings and compare its timestamp with the DTrack activity.

![Large ICMP traffic finding detail](../../../assets/screenshots/step-03-investigation/04-large-icmp-finding-detail.png)

The finding detail provides network context for the large-ICMP signal. Compare the source, destination, and time shown with the intermediate event. Temporal proximity alone does not prove a causal link.

**Step 1.9 — View the automatic ICMP drilldown (optional).** Open the row's drilldown only if you want to show the automatically populated supporting view.

![Search view automatically opened from the Large ICMP drilldown](../../../assets/screenshots/step-03-investigation/05-automatic-icmp-drilldown.png)

The Search view is a supporting detail. Its query and returned rows are tied to the captured record; use Intermediate findings to establish when the event occurred.

**Step 1.10 — Inspect the suspicious process-spawn entry.** Locate the process-spawn event in Intermediate findings, then note its timestamp and the parent and child process fields.

![Suspicious process-spawn finding detail](../../../assets/screenshots/step-03-investigation/06-process-spawn-detail.png)

The detail view helps explain which process launched another process. Verify the exact process names and event time in the current investigation before presenting the sequence.

**Step 1.11 — Inspect the Slack-related DNS/network entry.** Find the Slack-related item in Intermediate findings and record its time, domain, and any process context shown.

![Slack-related DNS finding detail](../../../assets/screenshots/step-03-investigation/07-slack-dns-finding-detail.png)

A DNS reference to **slack.com** is an observed domain indicator. It does not, on its own, establish that Slack was used as a command-and-control channel.

**Step 1.12 — View the automatic Slack drilldown (optional).** Follow the row's drilldown if you want to display its automatically populated Search view.

![Search view automatically opened from the Slack-related drilldown](../../../assets/screenshots/step-03-investigation/08-automatic-slack-drilldown.png)

No manual search entry is required. Treat this as optional supporting detail and return to Intermediate findings for the live record's timestamps and event sequence.

!!! warning "Verify the record before presenting"
    Several captures show **ES-00832**. The Navattic reference investigation is **ES-00346**. They are different records. Use the live finding group's Intermediate findings for the event order and its actual evidence.

!!! tip "Evidence language"
    Describe the observed executable activity, large ICMP traffic, process creation, and Slack-related DNS/network event. State the order supported by the timestamps, and separate that observation from any interpretation of intent.

[Next: Task 2 · Exposure Analytics](../task-02-exposure-analytics/index.md)
