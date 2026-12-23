# Topology

This is the topology shown in the dCloud guide, with the systems used in this walkthrough highlighted. The highlighted assets are Kali 1 and Kali 2, the Slate endpoint, FTD-72, and the Splunk host.

<div class="topology-reference" role="group" aria-label="dCloud lab topology with Kali, Slate, FTD-72, and Splunk highlighted">
  <img src="../assets/dcloud-topology-reference.png" alt="The dCloud lab topology. Highlighted systems: Kali 1 and Kali 2 in L2-VLAN-1, Slate in L2-VLAN-9, FTD-72, and ubuntu-splunk. The original topology and connections are preserved." />
  <span class="topology-mark topology-kali-one" aria-hidden="true"></span>
  <span class="topology-mark topology-kali-two" aria-hidden="true"></span>
  <span class="topology-mark topology-slate" aria-hidden="true"></span>
  <span class="topology-mark topology-ftd" aria-hidden="true"></span>
  <span class="topology-mark topology-splunk" aria-hidden="true"></span>
</div>

**Highlighted assets:** Kali 1 and Kali 2 are in the attacker segment; Slate is in L2-VLAN-9; FTD-72 and ubuntu-splunk are shown in their original dCloud positions. The Cisco Secure Client (CSC) app on Slate runs EVM and NVM. Source: [dCloud guide](https://d3cadmhpqakny6.cloudfront.net/about-this-demo/).

The screenshot preserves the dCloud topology layout and links. It is an environment overview, so use the live lab to confirm current service state and connectivity.

[:octicons-arrow-right-24: Continue to the Lazarus simulation](lazarus-simulation/index.md)
