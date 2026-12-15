# Step 1 · Mission Control

<nav class="scenario-tabs" aria-label="Lazarus scenario steps">
  <a class="active" href="../step-01-mission-control/index.md">1 · Mission Control</a>
  <a href="../step-02-finding-group-overview/index.md">2 · Finding group</a>
  <a href="../step-03-start-the-investigation/index.md">3 · Investigation</a>
  <a href="../step-04-exposure-analytics/index.md">4 · Exposure</a>
  <a href="../step-05-response-actions/index.md">5 · Response</a>
  <a href="../step-06-splunk-ai-assistance/index.md">6 · AI assistance</a>
</nav>

Begin in **Mission Control**, Splunk Enterprise Security's analyst queue. The queue brings findings and finding groups together so an analyst can select an investigation to review.

**Step 1.1 — Open the analyst queue.** Choose **Mission Control** in the Enterprise Security navigation. Set the time range and queue view to match the lab session.

![Mission Control analyst queue with finding groups](../../../assets/screenshots/step-01-mission-control/01-analyst-queue.png)

The queue lists records with fields such as title, entity, finding counts, urgency, status, and owner. Use the Slate endpoint name to locate the relevant group; counts and ordering can vary with the selected time range.

**Step 1.2 — Identify the Slate finding group.** Find the row associated with **slate-win10.traceableactions.com** and inspect its title and ID before opening it.

![Finding group row selected in the queue](../../../assets/screenshots/step-01-mission-control/02-finding-group-row.png)

The selected row is an example of a grouped investigation for Slate. Check the ID in your own session: the captures here include **ES-00832**, while the Navattic reference investigation is **ES-00346**. These are different records, so do not assume their metadata or evidence is identical.

**Step 1.3 — Open the investigation record.** Use the row's action or side panel to select **View investigation**.

![Finding group side panel with the View investigation action](../../../assets/screenshots/step-01-mission-control/03-open-investigation.png)

This takes you from the queue into the finding group's investigation view, where you can review its overview and intermediate findings.

[Next: Step 2 · Finding Group Overview](../step-02-finding-group-overview/index.md)
