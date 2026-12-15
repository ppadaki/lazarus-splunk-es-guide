# Lazarus Simulation Scenario

Follow these six steps to investigate the Lazarus simulation in Splunk Enterprise Security: introduce the queue, open the finding group, correlate intermediate findings, review exposure context, inspect the response plan, and use Splunk AI Assistance as a supporting analyst tool.

!!! info "Use the live finding group as the source of truth"
    Some screenshots show **ES-00832** while the reference walkthrough uses **ES-00346**. They illustrate the same Splunk workflow and related lab activity, but are not the same investigation record. Use the current values and timestamps from the finding group you opened.

## Steps

1. [Mission Control](steps/step-01-mission-control/index.md) — locate and open the investigation.
2. [Finding Group Overview](steps/step-02-finding-group-overview/index.md) — understand the grouped entity, scope, and evidence.
3. [Start the Investigation](steps/step-03-start-the-investigation/index.md) — trace the sequence through **Intermediate findings**.
4. [Exposure Analytics](steps/step-04-exposure-analytics/index.md) — put host activity in broader entity context.
5. [Response Actions](steps/step-05-response-actions/index.md) — review the Lazarus response plan and its guided tasks.
6. [Splunk AI Assistance](steps/step-06-splunk-ai-assistance/index.md) — summarize evidence, then verify AI claims.

The investigation sequence to demonstrate is: locate **7zFM.dtrack.exe** activity, compare it with **Large ICMP traffic** and the suspicious process-spawn finding, then identify the Slack-related DNS/C2 indicator. Keep the ordering anchored to timestamps shown in **Intermediate findings**; do not infer the order from screenshot filenames.

**Scenario entities:** Slate endpoint **192.168.249.113**; attacker/C2 **108.62.141.25**. See [Topology](../topology.md) for the network layout.
