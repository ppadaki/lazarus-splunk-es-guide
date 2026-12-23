# Topology

This simplified redraw uses the dCloud lab topology as its reference and highlights Kali 1 and Kali 2, the FTD-72 firewall, the Slate Windows endpoint, and Splunk Enterprise Security. On Slate, the Cisco Secure Client (CSC) app runs the EVM and NVM services. Solid arrows show the scenario traffic path; dashed arrows show network and endpoint telemetry.

![Lazarus dCloud topology highlighting the Kali 1 and Kali 2 attacker hosts, FTD-72 firewall, Slate endpoint with EVM and NVM services in Cisco Secure Client, and Splunk Enterprise Security](assets/lazarus-topology.svg)

In the dCloud reference, the Kali hosts and Slate endpoint are in separate lab segments. The diagram focuses on those systems and the FTD and Splunk components relevant to this walkthrough. NetFlow is shown flowing through Cisco Telemetry Broker to Secure Network Analytics.

Source: [About This Environment — Cisco XDR dCloud Instant Demo](https://d3cadmhpqakny6.cloudfront.net/about-this-demo/).

!!! note "Lab-specific details"
    This is a conceptual view of the lab traffic and telemetry relationships. Validate the live environment before using it as a deployment design.

[:octicons-arrow-right-24: Continue to the Lazarus simulation](lazarus-simulation/index.md)
