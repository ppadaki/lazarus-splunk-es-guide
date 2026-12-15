# Topology

The diagram adapts the dCloud environment layout to the Lazarus scenario: the attacker subnet is outside the CSR/Catalyst 8K router, and the Slate client subnet sits behind a Layer 2 FTD/firewall. The user-provided host addresses are shown on the relevant endpoints.

![Lazarus scenario topology: attacker, router, firewall, Slate endpoint, DNS path, telemetry broker, analytics, and Splunk ES](assets/lazarus-topology.svg)

The reference environment describes client devices behind a Layer 2 firewall, with the firewall behind a Catalyst 8K router. It places the attacker subnet outside the router and describes NetFlow flowing from the router through Cisco Telemetry Broker to Secure Network Analytics. The separate Secure Access DNS line reflects the scenario notes; its physical routing is not specified by the reference.

Source: [About This Environment — Cisco XDR dCloud Instant Demo](https://d3cadmhpqakny6.cloudfront.net/about-this-demo/).

!!! note "Lab-specific details"
    The topology is a conceptual view of the scenario’s data and traffic relationships. Validate product availability and actual traffic paths against the running lab before using it as a deployment design.

[:octicons-arrow-right-24: Continue to the Lazarus simulation](lazarus-simulation/index.md)
