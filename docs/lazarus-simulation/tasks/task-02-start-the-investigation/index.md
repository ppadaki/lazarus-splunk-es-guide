# Task 2 · Start the Investigation

<nav class="scenario-tabs" aria-label="Splunk Enterprise Instant Demo tasks">
  <a href="../task-01-identify-the-finding-group/index.md">Task 1 · Identify the group</a>
  <a class="active" href="../task-02-start-the-investigation/index.md">Task 2 · Investigation</a>
  <a href="../task-03-exposure-analytics/index.md">Task 3 · Exposure analytics</a>
  <a href="../task-04-response-actions/index.md">Task 4 · Response actions</a>
  <a href="../task-05-splunk-ai-assistant/index.md">Task 5 · AI assistant</a>
</nav>

Continue from the finding group opened in Task 1. Follow the Intermediate findings timeline to compare when the DTrack executable, large ICMP traffic, suspicious process-spawn, and Slack-related DNS/network indicators appear.

## Follow the Intermediate findings timeline

Use **Intermediate findings** as the primary evidence view. Follow the chronology displayed in the live group and open relevant rows to compare timestamps, detection names, entities, threat objects, and descriptions.

**Step 2.1 — Scan the timeline for the four scenario signals.** Locate the DTrack executable, large ICMP traffic, suspicious process-spawn, and Slack-related DNS/network entries. Record each timestamp from the current finding group before describing their order.

![Intermediate findings timeline and evidence table](../../../assets/screenshots/step-03-investigation/01-intermediate-findings.png)

The screenshot demonstrates where the intermediate findings and event context are displayed. Use the live panel—not screenshot filenames or a different record—to determine dates and ordering.

**Step 2.2 — Inspect the DTrack executable activity.** Locate **7zFM.dtrack.exe** in Intermediate findings and open its entry to review its displayed time and details.

![DTrack executable activity finding detail](../../../assets/screenshots/step-03-investigation/03-dtrack-finding-detail.png)

The detail capture illustrates executable/module activity associated with the DTrack filename. Confirm the timestamp and any path or process fields in the live record.

**Step 2.3 — View the automatic DTrack drilldown (optional).** If you open the finding's drilldown link, Splunk may populate a Search view automatically.

![Search view automatically opened from the DTrack drilldown](../../../assets/screenshots/step-03-investigation/02-automatic-dtrack-drilldown.png)

This is an automatically populated supporting view; no search needs to be entered for this walkthrough. Its query, time range, and results belong to the captured example. Return to Intermediate findings to continue the event timeline.

**Step 2.4 — Inspect the large ICMP traffic entry.** Find **Large ICMP traffic** in Intermediate findings and compare its timestamp with the DTrack activity.

![Large ICMP traffic finding detail](../../../assets/screenshots/step-03-investigation/04-large-icmp-finding-detail.png)

The finding detail provides network context for the large-ICMP signal. Compare the source, destination, and time shown with the intermediate event. Temporal proximity alone does not prove a causal link.

**Step 2.5 — View the automatic ICMP drilldown (optional).** Open the row's drilldown only if you want to show the automatically populated supporting view.

![Search view automatically opened from the Large ICMP drilldown](../../../assets/screenshots/step-03-investigation/05-automatic-icmp-drilldown.png)

The Search view is a supporting detail. Its query and returned rows are tied to the captured record; use Intermediate findings to establish when the event occurred.

**Step 2.6 — Inspect the suspicious process-spawn entry.** Locate the process-spawn event in Intermediate findings, then note its timestamp and the parent and child process fields.

![Suspicious process-spawn finding detail](../../../assets/screenshots/step-03-investigation/06-process-spawn-detail.png)

The detail view helps explain which process launched another process. Verify the exact process names and event time in the current investigation before presenting the sequence.

**Step 2.7 — Inspect the Slack-related DNS/network entry.** Find the Slack-related item in Intermediate findings and record its time, domain, and any process context shown.

![Slack-related DNS finding detail](../../../assets/screenshots/step-03-investigation/07-slack-dns-finding-detail.png)

A DNS reference to **slack.com** is an observed domain indicator. It does not, on its own, establish that Slack was used as a command-and-control channel.

**Step 2.8 — View the automatic Slack drilldown (optional).** Follow the row's drilldown if you want to display its automatically populated Search view.

![Search view automatically opened from the Slack-related drilldown](../../../assets/screenshots/step-03-investigation/08-automatic-slack-drilldown.png)

No manual search entry is required. Treat this as optional supporting detail and return to Intermediate findings for the live record's timestamps and event sequence.

!!! warning "Use the live group's timeline"
    These captures include **ES-00832**; the Navattic reference investigation is **ES-00346**. They are different records. Use the open finding group's Intermediate findings for its event order, timestamps, and evidence.

!!! tip "Evidence language"
    Describe the observed executable activity, large ICMP traffic, process creation, and Slack-related DNS/network event. State the order supported by the timestamps, and separate that observation from any interpretation of intent.

[Next: Task 3 · Exposure Analytics](../task-03-exposure-analytics/index.md)
