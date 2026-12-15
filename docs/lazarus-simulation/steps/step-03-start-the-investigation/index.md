# Step 3 · Start the Investigation

<nav class="scenario-tabs" aria-label="Lazarus scenario steps">
  <a href="../step-01-mission-control/index.md">1 · Mission Control</a>
  <a href="../step-02-finding-group-overview/index.md">2 · Finding group</a>
  <a class="active" href="../step-03-start-the-investigation/index.md">3 · Investigation</a>
  <a href="../step-04-exposure-analytics/index.md">4 · Exposure</a>
  <a href="../step-05-response-actions/index.md">5 · Response</a>
  <a href="../step-06-splunk-ai-assistance/index.md">6 · AI assistance</a>
</nav>

Use **Intermediate findings** as the primary evidence view for this walkthrough. Follow the chronology displayed in the live finding group and open each relevant row to compare its timestamp, detection, entity, threat object, and description. This is where you establish the order of activity.

**Step 3.1 — Start with the Intermediate findings list.** Expand the section and scan the displayed entries. Locate the DTrack executable, large ICMP traffic, suspicious process-spawn, and Slack-related DNS/network entries. Record the timestamps shown in the current finding group.

![Intermediate findings timeline and evidence table](../../../assets/screenshots/step-03-investigation/01-intermediate-findings.png)

Use the timestamps in this panel to describe the sequence. The capture is an example: verify the date range, timestamps, and exact row names in the live group. Earlier captures from a separate group may begin on a different date.

**Step 3.2 — Inspect the DTrack drilldown example.** The **7zFM.dtrack.exe** entry is the first requested signal. Open its intermediate-finding row in the live panel to inspect the displayed timestamp and details.

![DTrack executable activity finding detail](../../../assets/screenshots/step-03-investigation/03-dtrack-finding-detail.png)

The detail capture illustrates executable/module activity associated with the DTrack filename. Use the live Intermediate findings entry to establish when it occurred and whether the shown path or process fields are present in your record.

**Step 3.3 — Review the automatic DTrack drilldown (optional).** If useful, open the DTrack row's drilldown and show the pre-populated supporting view.

![Search view automatically opened from the DTrack drilldown](../../../assets/screenshots/step-03-investigation/02-automatic-dtrack-drilldown.png)

Splunk populated this Search view from the finding's drilldown. No manual search entry is required. The query, time range, and results belong to the captured example; return to Intermediate findings to continue the timeline.

**Step 3.4 — Inspect the large ICMP entry.** Locate **Large ICMP traffic** in Intermediate findings, then compare its timestamp with the DTrack activity.

![Large ICMP traffic finding detail](../../../assets/screenshots/step-03-investigation/04-large-icmp-finding-detail.png)

This included-finding detail provides network context for the large-ICMP signal. Compare the source, destination, and time shown with the intermediate event. Do not infer that the two events are causally related from proximity alone.

**Step 3.5 — Review the automatic ICMP drilldown (optional).** If you open the drilldown link, Splunk may populate its Search view automatically. Use this capture only as supporting detail; the Intermediate findings panel remains the source for ordering events.

![Search view automatically opened from the Large ICMP drilldown](../../../assets/screenshots/step-03-investigation/05-automatic-icmp-drilldown.png)

This is a UI example of a pre-populated drilldown, not a query the guide asks you to write. The time range and results belong to the captured record.

**Step 3.6 — Inspect the suspicious process-spawn entry.** Return to Intermediate findings, locate the process-spawn event, and note its timestamp and the parent and child process fields.

![Suspicious process-spawn finding detail](../../../assets/screenshots/step-03-investigation/06-process-spawn-detail.png)

The detail view helps explain which process launched another process. Confirm the exact process names and event time in the current investigation before presenting them as part of the sequence.

**Step 3.7 — Inspect the Slack-related DNS/network entry.** Find the Slack-related item in Intermediate findings and record its time, domain, and any process context shown.

![Slack-related DNS finding detail](../../../assets/screenshots/step-03-investigation/07-slack-dns-finding-detail.png)

A DNS reference to **slack.com** is an observed domain indicator. By itself, it does not establish that Slack was used as a command-and-control channel; describe the telemetry and its context accurately.

**Step 3.8 — Review the automatic Slack drilldown (optional).** Follow the row's drilldown only if you want to show the automatically populated supporting view.

![Search view automatically opened from the Slack-related drilldown](../../../assets/screenshots/step-03-investigation/08-automatic-slack-drilldown.png)

Splunk populated this Search view from the finding's drilldown. No manual search entry is required for the walkthrough. Its query, time range, and results belong to the captured example, not necessarily the live investigation.

The investigation does not require switching to Search or Events; return to Intermediate findings to compare timestamps and establish the event order.

!!! warning "Check the record before presenting"
    The automatic drilldown captures show **ES-00832**. The Navattic reference investigation is **ES-00346**. Treat the screenshots as interface examples and use the live record's Intermediate findings for its evidence and chronology.

[Next: Step 4 · Exposure Analytics](../step-04-exposure-analytics/index.md)
