# Task 2 · Start the Investigation

<nav class="scenario-tabs" aria-label="Splunk Enterprise Instant Demo tasks">
  <a href="../task-01-identify-the-finding-group/index.md">Task 1 · Identify the group</a>
  <a class="active" href="../task-02-start-the-investigation/index.md">Task 2 · Investigation</a>
  <a href="../task-03-exposure-analytics/index.md">Task 3 · Exposure analytics</a>
  <a href="../task-04-response-actions/index.md">Task 4 · Response actions</a>
  <a href="../task-05-splunk-ai-assistant/index.md">Task 5 · AI assistant</a>
</nav>

Continue from the finding group opened in Task 1. Follow the Intermediate findings timeline to compare when the executable, network traffic, suspicious process-spawn, and process related DNS/network indicators appear.

## Follow the Intermediate findings timeline

Use **Intermediate findings** as the primary evidence view. Lets start our investigations by review intermediate findings and open relevant searches, rows to compare timestamps, detection names, entities, threat objects, and descriptions.

**Step 5: Intermediate findings timeline.** 

This is the Intermediate findings timeline for the investigation. Each yellow item represents a contributing finding, positioned by when it was observed. We can see several kinds of activity here, including a suspicious DNS query for slack.com, coldpotato.exe, a whoami.exe process spawn, and command-line activity. The timeline helps us compare when these signals occurred. We can scroll timeline to right to see the entire timeline. We will comeback to **Threat Topology** later point.

![Intermediate findings timeline and evidence table](../../../assets/screenshots/step-03-investigation/01-intermediate-findings.png)



**Step 6: Inspect the DTrack executable activity.** 

Scroll down to locate **7zFM.dtrack.exe** in Intermediate findings and expand the finding to inspect the executable activity behind the timeline entry. The event is associated with the Slate asset and identifies 7zFM.dtrack.exe in the Downloads folder. The detection, Windows Executable in Loaded Modules, flags an executable loaded as a module. Its ATT&CK tags provide context for the type of behavior detected. This is an interesting lead. Note the event timestamps shows at Oct 28, 2026, 13:25. Click on **"View Contributing Events"**, It opens the search tab. Modify the date to 28th Oct as we are interested in the same day. Results are populated now. Scroll right to see the events. We get to know these are sysmon events


![DTrack executable activity finding detail](../../../assets/screenshots/step-03-investigation/03-dtrack-finding-detail.png)

The detail capture illustrates executable/module activity associated with the DTrack filename.


![Search view automatically opened from the DTrack drilldown](../../../assets/screenshots/step-03-investigation/02-automatic-dtrack-drilldown.png)


**Step 7 — Inspect the large ICMP traffic entry.** 

Scroll down & find **Large ICMP traffic** in Intermediate findings. This finding shows large ICMP traffic from the Slate endpoint, 192.168.249.113, to the external address 108.62.141.25. The detection flagged traffic above its 1,000-byte threshold and maps the behavior to the ATT&CK command-and-control tactic. From here, we can open the contributing events or the detection results to inspect the underlying network records.

![Large ICMP traffic finding detail](../../../assets/screenshots/step-03-investigation/04-large-icmp-finding-detail.png)

The drilldown shows multiple ICMP events in the selected time range between Slate and 108.62.141.25 & one is to 208.67.222.222. The byte counts help us compare the observed traffic and understand why the detection fired. We should use the event details and surrounding evidence to assess the activity

![Search view automatically opened from the Large ICMP drilldown](../../../assets/screenshots/step-03-investigation/05-automatic-icmp-drilldown.png)

The Search view is a supporting detail.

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
    These captures show example records. Use the open finding group's Intermediate findings for its event order, timestamps, and evidence.

!!! tip "Evidence language"
    Describe the observed executable activity, large ICMP traffic, process creation, and Slack-related DNS/network event. State the order supported by the timestamps, and separate that observation from any interpretation of intent.

[Next: Task 3 · Exposure Analytics](../task-03-exposure-analytics/index.md)
