# Step 3 · Start the Investigation

<nav class="scenario-tabs" aria-label="Lazarus scenario steps">
  <a href="../step-01-mission-control/index.md">1 · Mission Control</a>
  <a href="../step-02-finding-group-overview/index.md">2 · Finding group</a>
  <a class="active" href="../step-03-start-the-investigation/index.md">3 · Investigation</a>
  <a href="../step-04-exposure-analytics/index.md">4 · Exposure</a>
  <a href="../step-05-response-actions/index.md">5 · Response</a>
  <a href="../step-06-splunk-ai-assistance/index.md">6 · AI assistance</a>
</nav>

Use **Intermediate findings** as the primary evidence view. Work from its displayed chronology and open each relevant row to compare its timestamp, detection, entity, threat object, and description.

1. In the Intermediate findings panel, locate the row referencing **7zFM.dtrack.exe**. Record the timestamp and exact path/name shown.
2. Continue through the timeline and locate **Large ICMP traffic**. Compare its timestamp and source/destination with the executable activity.
3. Find the suspicious process-spawn item. Record the parent and child process exactly as shown.
4. Locate the Slack-related DNS/network item and record its domain, process, and timestamp.
5. Compare timestamps in the live panel to explain the sequence. Only describe a causal link if the telemetry supports it.

![Intermediate findings timeline and evidence table](../../../assets/screenshots/step-03-investigation/01-intermediate-findings.png)

## Detection details

These captures show included-finding details from the lab environment. They can help explain each detection, but the live **Intermediate findings** timeline remains the place to establish event ordering.

![DTrack executable activity finding detail](../../../assets/screenshots/step-03-investigation/03-dtrack-finding-detail.png)

![Large ICMP traffic finding detail](../../../assets/screenshots/step-03-investigation/04-large-icmp-finding-detail.png)

![Suspicious process-spawn finding detail](../../../assets/screenshots/step-03-investigation/06-process-spawn-detail.png)

![Slack-related DNS finding detail](../../../assets/screenshots/step-03-investigation/07-slack-dns-finding-detail.png)

## Automatic drilldown captures

The screenshots below are included because Splunk populated the Search view automatically when its drilldown link was clicked. They are not searches manually authored for this guide. Treat them as optional supporting detail; the investigation walkthrough does not require switching to Search or Events.

!!! warning "Verify the current record"
    These automatic drilldown captures also show **ES-00832**. Their search parameters, time ranges, and returned rows belong to that captured record. Use the live finding group's Intermediate findings when presenting ES-00346.

![Search view automatically opened from the DTrack drilldown](../../../assets/screenshots/step-03-investigation/02-automatic-dtrack-drilldown.png)

![Search view automatically opened from the Large ICMP drilldown](../../../assets/screenshots/step-03-investigation/05-automatic-icmp-drilldown.png)

![Search view automatically opened from the Slack-related drilldown](../../../assets/screenshots/step-03-investigation/08-automatic-slack-drilldown.png)

!!! tip "Evidence language"
    Describe what was observed: executable activity, large ICMP traffic, process creation, and a Slack-related DNS indicator. A domain such as **slack.com** on its own does not prove that Slack was used as a C2 channel.

[Next: Step 4 · Exposure Analytics](../step-04-exposure-analytics/index.md)
