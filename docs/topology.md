# Topology

The diagram below is the dCloud lab topology, annotated to call out the systems and services relevant to this walkthrough. The orange boxes and labels identify the attacker subnet, the endpoint assets, the network controls, and the security monitoring portfolio.

![Annotated dCloud lab topology showing Kali hosts in the attacker subnet; Slate and its endpoint services; the CSR and L2 firewall; and the security portfolio, including Splunk, SNA, FMC, CTB, and Endace.](assets/dcloud-topology-annotated.png)

[Open the full-size annotated topology](assets/dcloud-topology-annotated.png) to read the labels more clearly.

### Reading the topology

- **Attacker subnet:** Kali 1 and Kali 2 are grouped in the attacker subnet. They are the lab's attacker-side hosts.
- **Assets:** This section includes Slate and other lab endpoints. Slate runs Cisco Secure Client (CSC), with EVM and NVM, as well as Secure Access Umbrella, Cisco Secure Endpoint, and a Splunk Universal Forwarder, as labeled in the diagram.
- **Network path and segmentation:** The CSR and L2 firewall connect the lab segments. The VLAN labels show how systems are separated across the environment; the connecting lines show the topology links.
- **Security portfolio:** The blue teaming area groups monitoring and security components, including Splunk, Secure Network Analytics (SNA), FMC, Cisco Telemetry Broker (CTB), and Endace.

Use the diagram to orient yourself to where the Slate endpoint, Kali hosts, firewall, and monitoring tools sit in the lab. The connections describe the environment layout; they do not by themselves prove an attack path or show that a service is currently active. Source: [dCloud guide](https://d3cadmhpqakny6.cloudfront.net/about-this-demo/).

[:octicons-arrow-right-24: Continue to the Lazarus simulation](lazarus-simulation/index.md)
