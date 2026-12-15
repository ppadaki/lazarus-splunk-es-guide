# Lazarus Simulation Scenario

## Objective

Use the finding group’s **Intermediate findings** to trace the scenario sequence on Slate:

1. Locate the suspicious DTrack executable activity (`7zFM.dtrack.exe`; confirm the exact spelling in the finding details).
2. Follow the large ICMP traffic finding and note its source and destination.
3. Review the suspicious process-spawn finding and connect it to the endpoint activity.
4. Identify the Slack-related command-and-control indicator (`slack.com`) in the findings and explain what the evidence does and does not establish.

Use the **Intermediate findings** timeline and its detail fields as the primary path for this walkthrough. If you need to narrow the list, use the filter inside the Intermediate findings table. Stay in that panel rather than switching to Events or Search. The demonstration’s goal is to correlate these signals in context, not to treat any single alert as proof of compromise.

## Investigation flow

### 1. Start with the endpoint finding group

Open the finding group for `slate-win10.traceableactions.com` and review its included findings and intermediate findings count. Confirm the entity and time range shown by the current lab session.

### 2. Find the executable activity

In **Intermediate findings**, locate the entry that references `7zFM.dtrack.exe`. Record its timestamp, detection name, threat object, and any related parent or child process shown in the finding details.

### 3. Follow the network signal

Locate the **Large ICMP traffic** finding. Compare its time and endpoints with the executable and process findings. The lab evidence has referenced traffic from `192.168.249.113` to `108.62.141.25`; verify those values in the current finding before presenting them.

### 4. Connect the spawned process

Review the suspicious process-spawn finding and note the parent process, child process, and command line displayed in the intermediate finding. Explain how it fits the sequence while distinguishing observed telemetry from inferred intent.

### 5. Surface the Slack C2 indicator

Review the DNS or network intermediate finding that references `slack.com`. Describe it as a suspicious service/domain indicator in the lab context; a domain match alone does not prove that Slack was used as a command-and-control channel.

## Presenter notes

- Keep the sequence anchored to the intermediate finding timestamps. The lab’s date range and displayed times can vary by finding group.
- Use the threat object, detection, description, and entity fields to explain each pivot.
- Do not infer that one event caused another unless the finding details establish the relationship.
- Treat the exercise as a controlled simulation and do not run or retrieve the named binaries.

## Evidence worksheet

| Step | What to capture from the intermediate finding | Value |
| --- | --- | --- |
| Executable | Timestamp, detection, executable/threat object | Add during demo |
| Large ICMP | Timestamp, source, destination, finding description | Add during demo |
| Process spawn | Timestamp, parent, child, command line | Add during demo |
| Slack indicator | Timestamp, query/domain, source endpoint | Add during demo |
