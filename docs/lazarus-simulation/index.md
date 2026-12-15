# Splunk Enterprise Instant Demo · Lazarus Scenario

Follow four tasks to explore the Lazarus instant demo in Splunk Enterprise Security. Start by identifying the finding group and reviewing its Intermediate findings, then explore Exposure Analytics, the response plan, and Splunk AI Assistant.

!!! info "Use the live finding group as the source of truth"
    Some screenshots show **ES-00832** while the reference walkthrough uses **ES-00346**. They illustrate the same Splunk workflow and related lab activity, but are not the same investigation record. Use the current values and timestamps from the finding group you opened.

## Demo tasks

1. [Task 1 · Identify the Finding Group](tasks/task-01-identify-the-finding-group/index.md) — use Mission Control, review the group overview, and follow the Intermediate findings timeline.
2. [Task 2 · Exposure Analytics](tasks/task-02-exposure-analytics/index.md) — put host activity in broader entity context.
3. [Task 3 · Response Actions](tasks/task-03-response-actions/index.md) — review the Lazarus response plan and its guided tasks.
4. [Task 4 · Splunk AI Assistant — Analyst Saviour](tasks/task-04-splunk-ai-assistant/index.md) — organize evidence with AI and verify its claims.

The investigation sequence to demonstrate is: locate **7zFM.dtrack.exe** activity, compare it with **Large ICMP traffic** and the suspicious process-spawn finding, then identify the Slack-related DNS/C2 indicator. Keep the ordering anchored to timestamps shown in **Intermediate findings**; do not infer the order from screenshot filenames.

**Scenario entities:** Slate endpoint **192.168.249.113**; attacker/C2 **108.62.141.25**. See [Topology](../topology.md) for the network layout.
