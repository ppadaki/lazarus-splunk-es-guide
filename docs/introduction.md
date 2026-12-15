# Introduction

Splunk Enterprise Security (ES) helps security teams bring data from across their environment into a shared investigation workflow. Analysts can review notable activity, findings, entities, timelines, and response context in one place.

This instant demo follows a Lazarus-themed scenario on the Windows endpoint `slate-win10.traceableactions.com` (`192.168.249.113`). The walkthrough connects endpoint and network signals so a demo participant can trace suspicious execution, unusual traffic, and command-and-control indicators through the available findings.

## Integrations in the scenario

Splunk supports Cisco security data integrations through the Cisco Security Cloud app and product-specific add-ons. The precise data sources enabled depend on the lab configuration.

| Product or source | Role in this walkthrough |
| --- | --- |
| Splunk Enterprise Security | Investigation workspace for findings, entities, and response context |
| Cisco Endpoint Visibility Module (EVM) | Endpoint process and host activity |
| Cisco Network Visibility Module (NVM) | Network connection visibility from the endpoint |
| Cisco Secure Endpoint | Endpoint protection and telemetry |
| Cisco Secure Firewall / FTD | Firewall and intrusion telemetry |
| Cisco Secure Network Analytics (SNA) | Network behavior and traffic analytics |
| Cisco Secure Access | DNS security path referenced by this scenario |

Splunk documents Cisco Security Cloud integrations for products such as Secure Firewall, Secure Endpoint, Secure Network Analytics, EVM, and NVM. Secure Access/Umbrella data can also be onboarded through a Splunk add-on. Integration availability does not mean every product or data source is enabled in this demo.

References: [Integrated Enterprise Value for Cisco data](https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/10.6/cisco-source-type-benefit/integrated-enterprise-value-for-cisco-data).

## Who this guide is for

- **Customers and sales teams:** understand the security outcomes the demo illustrates.
- **Demo players and technical sales:** follow the scenario and narrate how multiple signals connect.
- **Security practitioners:** use the intermediate findings as investigation pivots and validate their context.

[:octicons-arrow-right-24: Continue to the topology](topology.md)
