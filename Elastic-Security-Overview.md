This document is intended to cover and explain basic threat hunting in Elastic Security for new and seasoned SOC analysts. Most of the information here is sourced directly from the referenced documents provided in section links. Click the links for deeper dives into topics using official documentation. 

This document was built for Elastic Stack v8.2, it should be reviewed & updated periodically to maintain accuracy to source documentation.

## [[1]](https://www.elastic.co/guide/en/security/current/es-overview.html#es-overview) - Elastic Security
Elastic Security combines SIEM threat detection features with endpoint prevention and response capabilities in one solution. These analytical and protection capabilities, leveraged by the speed and extensibility of Elasticsearch, enable analysts to defend their organization from threats before damage and loss occur.

Elastic Security provides the following security benefits and capabilities:

- A detection engine to identify attacks and system misconfigurations
- A workspace for event triage and investigations
- Interactive visualizations to investigate process relationships
- Inbuilt case management with automated actions
- Detection of signatureless attacks with prebuilt machine learning anomaly jobs and detection rules

### [[1.1]](https://www.elastic.co/what-is/limitless-xdr) - Limitless XDR
Security vendors are using the term "XDR" (eXtended Detection & Response) with increasing frequency, applying varied definitions to suit their respective technologies. The term began as an evolution of EDR (endpoint detection and response), and tried to encapsulate the need for varied data sources in the investigative process by using "X" for "eXtended." Through all the varying definitions, the core concepts remain:

- **Visibility**: The exponential growth of data makes a security practitioner's job increasingly difficult. They need a central place to conduct analysis, root-cause identification, and remediation planning.
- **Analytics**: This central collection of data cannot be a data swamp. It must give users a flexible framework to compose, enable, and monitor new analytics use cases at scale. It should also seamlessly integrate with analyst workflows to prioritize and build the attack narrative.
- **Response**: This central solution delivers an effective incident response. Users need a way to remediate attacks — preventing them before they even start is all the better. Ransomware "detection" does not help an organization. Native endpoint security allows for reducing mean time to remediate (MTTR) to zero.

The Elastic Security solution encompasses this concept from start to finish.

### [[1.2]](https://www.elastic.co/guide/en/security/current/es-ui-overview.html#es-ui-overview) - Elastic Security UI
The Elastic Security app is a highly interactive workspace designed for security analysts. It provides a clear overview of events and alerts from your environment, and you can use the interactive UI to drill down into areas of interest.

The Elastic Security app contains the following pages that enable analysts to view, analyze, and manage security data:

- [Overview](https://www.elastic.co/guide/en/security/current/es-ui-overview.html#overview-ui) - Shows a high-level snapshot view of detections, external alerts, and event trends. These trends are useful to assess overall system health and find anomalies that may require further investigation.
- [Alerts](https://www.elastic.co/guide/en/security/current/detection-engine-overview.html) -  View and manage all alerts to monitor activity within your network. 
- [Rules](https://www.elastic.co/guide/en/security/current/rules-ui-management.html) - View and manage all detection rules. 
- [Exception lists](https://www.elastic.co/guide/en/security/current/detections-ui-exceptions.html) - View and manage all rule exceptions. 
- [Hosts](https://www.elastic.co/guide/en/security/current/hosts-overview.html) - Provides key metrics regarding host-related security events, and a set of data tables that let you interact with Timeline
- [Network](https://www.elastic.co/guide/en/security/current/network-page-overview.html) - Provides key network activity metrics via an interactive map and network event tables that enable interaction with Timeline. 
- [Timelines](https://www.elastic.co/guide/en/security/current/timelines-ui.html) - Used to investigate alerts and complex threats, such as lateral movement of malware across hosts in your network. Timelines are responsive and allow you to share your findings among other team members.
- [Cases](https://www.elastic.co/guide/en/security/current/cases-overview.html) - Used to open and track security issues directly in the Elastic Security app. 
- [Endpoints](https://www.elastic.co/guide/en/security/current/admin-page-ov.html) - Shows hosts that are currently running Endpoint Security. 
- [Trusted applications](https://www.elastic.co/guide/en/security/current/trusted-apps-ov.html) - Add applications that should be trusted by Endpoint Security. Used to prevent conflicts caused by Endpoint on another application that can cause stability/performance issues on a host. 
- [Event filters](https://www.elastic.co/guide/en/security/current/event-filters.html) - Event filters allow admins to filter endpoint events that you do not need or want stored in Elasticsearch. 
- [Host isolation exceptions](https://www.elastic.co/guide/en/security/current/host-isolation-exceptions.html) - Allows you to specify IP addresses that allow communication with isolated hosts, even when blocked from the rest of your network

### [[1.3]](https://github.com/elastic/detection-rules) - Detection Rules
TBD, might move to separate article.

## [[2]](https://www.elastic.co/guide/en/fleet/current/fleet-overview.html) - Elastic Agent
Elastic Agent is a single, unified agent that you deploy to hosts or containers to collect data and send it to the Elastic Stack. Behind the scenes, Elastic Agent runs the Beats shippers or Elastic Endpoint required for your configuration.

### [[2.1]](https://docs.elastic.co/en/integrations) - Integrations
Our integrations provide an easy way to connect Elastic to external services and systems, and quickly get insights or take action. They can collect new sources of data, and they often ship with out-of-the-box assets like dashboards, visualizations, and pipelines to extract structured fields out of logs and events. This makes it easier to get insights within seconds. Integrations are available for popular services and platforms like Nginx or AWS, as well as many generic input types like log files.

Kibana provides a web-based UI to add and manage integrations. You can browse a unified view of available integrations that shows both Elastic Agent and Beats integrations.

### [[2.2]](https://www.elastic.co/guide/en/fleet/current/agent-policy.html) - Agent Policies
A policy is a collection of inputs and settings that defines the data to be collected by an Elastic Agent. Each Elastic Agent can only be enrolled in a single policy.

Within an Elastic Agent policy is a set of individual integration policies. These integration policies define the settings for each input type. The available settings in an integration depend on the version of the integration in use.

### [[2.3]](https://www.elastic.co/guide/en/fleet/current/beats-agent-comparison.html) - Agent vs Beats
If you have some familiarity with our Beats products, each of our Beat solutions (Filebeat, Metricbeat, Heartbeat, Packetbeat, etc.) come with preconfigured modules. Each of these modules is designed to provide a way of ingesting a particular dataset. For example, Filebeat has a Cisco module that allows a user to directly ingest logs from a Cisco firewall. Beats are lightweight log shippers designed to quickly pick up and move data to an Elasticsearch cluster for search. 

For someone just starting out, getting these modules to ship logs can be a bit of a hassle when it comes down to it. Not only does a user have to install and configure their Beat instance, they have to configure the module as well along with establishing proper permissions to ship logs to the stack. For SOC analysts this can go too far into the weeds when they want to run threat hunting exercises.

## [[3]](https://attack.mitre.org/) - MITRE ATT&CK®
MITRE ATT&CK® is a globally-accessible knowledge base of adversary tactics and techniques based on real-world observations. The ATT&CK knowledge base is used as a foundation for the development of specific threat models and methodologies in the private sector, in government, and in the cybersecurity product and service community.

With the creation of ATT&CK, MITRE is fulfilling its mission to solve problems for a safer world — by bringing communities together to develop more effective cybersecurity. ATT&CK is open and available to any person or organization for use at no charge.

### [3.1] - MITRE Framework
MITRE ATT&CK® is a globally-accessible knowledge base of adversary tactics and techniques based on real-world observations. The ATT&CK knowledge base is used as a foundation for the development of specific threat models and methodologies in the private sector, in government, and in the cybersecurity product and service community.

With the creation of ATT&CK, MITRE is fulfilling its mission to solve problems for a safer world — by bringing communities together to develop more effective cybersecurity. ATT&CK is open and available to any person or organization for use at no charge.

### [[3.1.1]](https://attack.mitre.org/tactics/enterprise/) - Tactics
Tactics represent the "why" of an ATT&CK technique or sub-technique. It is the adversary's tactical goal: the reason for performing an action. For example, an adversary may want to achieve credential access.

| ID	| Name	| Description | 
| --- | --- | --- |
| [TA0043](https://attack.mitre.org/tactics/TA0043)	| Reconnaissance	| The adversary is trying to gather information they can use to plan future operations. |
| [TA0042](https://attack.mitre.org/tactics/TA0042/) | Resource Development	| The adversary is trying to establish resources they can use to support operations. |
| [TA0001](https://attack.mitre.org/tactics/TA0001/) | Initial Access	| The adversary is trying to get into your network. |
| [TA0002](https://attack.mitre.org/tactics/TA0002/) | Execution	| The adversary is trying to run malicious code. |
| [TA0003](https://attack.mitre.org/tactics/TA0003/) | Persistence	| The adversary is trying to maintain their foothold. |
| [TA0004](https://attack.mitre.org/tactics/TA0004/) | Privilege Escalation	| The adversary is trying to gain higher-level permissions. |
| [TA0005](https://attack.mitre.org/tactics/TA0005/) | Defense Evasion	| The adversary is trying to avoid being detected. |
| [TA0006](https://attack.mitre.org/tactics/TA0006/) | Credential Access	| The adversary is trying to steal account names and passwords. |
| [TA0007](https://attack.mitre.org/tactics/TA0007/) | Discovery	| The adversary is trying to figure out your environment. |
| [TA0008](https://attack.mitre.org/tactics/TA0008/) | Lateral Movement	| The adversary is trying to move through your environment. |
| [TA0009](https://attack.mitre.org/tactics/TA0009/) | Collection	| The adversary is trying to gather data of interest to their goal. |
| [TA0011](https://attack.mitre.org/tactics/TA0011/) | Command and Control	| The adversary is trying to communicate with compromised systems to control them. |
| [TA0010](https://attack.mitre.org/tactics/TA0010/) | Exfiltration	| The adversary is trying to steal data. |
| [TA0040](https://attack.mitre.org/tactics/TA0040/) | Impact	| The adversary is trying to manipulate, interrupt, or destroy your systems and data. |

### [[3.1.2]](https://attack.mitre.org/techniques/enterprise/) - Techniques
Techniques represent 'how' an adversary achieves a tactical goal by performing an action. For example, an adversary may dump credentials to achieve credential access.

Techniques fall under a particular tactic category as mentioned in the previous section. In example, the [Account Manipulation](https://attack.mitre.org/techniques/T1098/) technique is a "Persistence" tactic as its trying to maintain an established connection to a compromised host. Techniques often have sub-techniques that fall under the same 'how' but are specific instances of it. 

### [[3.1.3]](https://attack.mitre.org/mitigations/enterprise/) - Mitigations
Mitigations represent security concepts and classes of technologies that can be used to prevent a technique or sub-technique from being successfully executed.

While not as important for the involved threat hunting exercise, its important to outline that the MITRE framework also shows mitigations for each threat. 


### [3.2] - Caldera
CALDERA™ is a cyber security platform designed to easily automate adversary emulation, assist manual red-teams, and automate incident response. It is built on the MITRE ATT&CK™ framework and is an active research project at MITRE.

CALDERA can be used to test endpoint security solutions and assess a network's security posture against the common post-compromise adversarial techniques contained in the ATT&CK model. CALDERA leverages the ATT&CK model to identify and replicate adversary behaviors as if a real intrusion is occurring. This enables automated assessments of a network's susceptibility to adversary success, allowing organizations to see their networks through the eyes of an advanced persistent threat on-demand and to verify defenses and security configuration based upon known threat techniques. CALDERA uses an adversary representation language, the ATT&CK profile, a decision engine to process gathered knowledge and choose subsequent actions, and an agent to conduct the operation. Use of CALDERA can reduce resources needed for assessments and allow red teams to focus on sophisticated solutions to harder problems. It will also allow organizations to more rapidly tune behavioral-based intrusion detection systems as they are deployed.

CALDERA is complementary to other forms of security assessment. A network's security posture is commonly assessed based on software patch levels, security controls, and defender tools. While many intrusion detection tools rely on searching for known threat indicators which change frequently, assessments and adversary detection are rarely based upon adversary behavior. This leaves defenders guessing how they would detect and respond to active threats. CALDERA helps defenders move beyond detection of indicators of compromise to detection and response of adversary behavior.

In addition to the open-source version of CALDERA, MITRE maintains a closed-source version that features additional capabilities, including better scalability to more endpoints. To discuss licensing or collaboration activities on closed-source CALDERA, please contact MITRE's TTO.

### [[3.2.1]](https://caldera.readthedocs.io/en/latest/Learning-the-terminology.html#learning-the-terminology) - Caldera Terminology
Here's a basic overview of the most commonly used elements in the Caldera UI:

| Element	| Description | 
| --- |  --- |
| Agents | Software programs that connect back to CALDERA at certain intervals to get instructions. Agents communicate with the CALDERA server via a contact method, initially defined at agent install. |
| Abilities | specific ATT&CK tactic/technique implementation which can be executed on running agents. Abilities will include the command(s) to run, the platforms / executors the commands can run on (ex: Windows / PowerShell), payloads to include, and a reference to a module to parse the output on the CALDERA server. |
| [Adversaries](https://caldera.readthedocs.io/en/latest/Learning-the-terminology.html#abilities-and-adversaries) | Adversary profiles are groups of abilities, representing the tactics, techniques, and procedures (TTPs) available to a threat actor. Adversary profiles are used when running an operation to determine which abilities will be executed. |
| [Operations](https://caldera.readthedocs.io/en/latest/Learning-the-terminology.html#operations) | Operations run abilities on agent groups. Adversary profiles are used to determine which abilities will be run and agent groups are used to determine which agents the abilities will be run on. |

### [3.2.2] - Elastic Security Use Case

CALDERA is extremely useful to run real-world threats on a host protected by our Endpoint Security agents deployed through Elastic Agent. It effectively allows an analyst to play red team/blue team simultaneously with real world threats. Elastic Security is heavily built on MITRE framework, most of our pre-built Alert rules are based off it. There's also several built-in tutorials in the CALDERA platform that allow novice SOC analysts to easily pick up the process. 
> 
***

## [[4]]() - Terms Glossary 
| Term | Definition |
| --- |  --- |
|  |  | 
| [SIEM](https://csrc.nist.gov/glossary/term/security_information_and_event_management_tool) | Security Information and Event Management (SIEM) is an application that provides the ability to gather security data from information system components and present that data as actionable information via a single interface. |
| [TTP](https://csrc.nist.gov/glossary/term/Tactics_Techniques_and_Procedures) | Tactics, Techniques, and Procedures (TTPs) are behaviors of an actor. A tactic is the highest-level description of this behavior, while techniques give a more detailed description of behavior in the context of a tactic, and procedures an even lower-level, highly detailed description in the context of a technique. | 
|  |  | 
|  |  | 


## [[5]]() - Construction Zone
 
https://www.elastic.co/training/elastic-security-quick-start

https://www.youtube.com/watch?v=SUYpkF_j4Ug&list=PLhLSfisesZIu91mWjY4ZXNqOfwlnnOi2U

https://www.elastic.co/guide/en/fleet/current/elastic-agent-installation.html#:~:text=Elastic%20Agent%20is%20a%20single,Endpoint%20required%20for%20your%20configuration.

https://www.elastic.co/guide/en/security/current/rules-ui-management.html#enable-detection-rules

https://attack.mitre.org/
https://github.com/mitre/caldera
https://www.mitre.org/research/technology-transfer/open-source-software/caldera%E2%84%A2

![test](https://www.elastic.co/guide/en/security/current/images/workflow.png)

[![Watch the video](https://i.imgur.com/vKb2F1B.png)](https://youtu.be/vt5fpE0bzSY)