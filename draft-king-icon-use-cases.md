---
title: "Use Cases for Agent Observability, Intervention and Control"
abbrev: "ICON Use Cases"
category: info

docname: draft-king-icon-use-cases-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
# area: AREA
# workgroup: "RTG"
keyword:
 - Agent Observability
 - AI Guardrail
 - Artificial Intelligence
 - Use Cases

author:
-
  fullname: Reza Rokui
  organization: Ciena
  email: rrokui@ciena.com
-
  fullname: Daniel King
  organization: Lancaster University
  email: d.king@lancaster.ac.uk
-
  fullname: MingShuang Jing
  organization: Huawei
  email: jinmingshuang@huawei.com


normative:

informative:

 ICON:
   title:  Observability, Intervention and Control of Network Management Agent
   target: https://github.com/billwuqin/Agent-Observability-Intervention-Control
   date: 2026

--- abstract

This document depicts use cases for Agent Observability, Intervention and
Control based on Network Operator experiements. The use cases are
break down into the follwing two categories.  Category 1 use cases
present situations where AI gudardrail protection is provided to a single
Agent senarios.  Category 2 use cases presents where AI guardrail protection is
provided to multi-Agent interaction scenarios.

--- middle

# Introduction

The integration of artificial intelligence into network operations promises greater
automation, faster troubleshooting, and adaptive resource management. However,
because AI-native operations are inherently non-deterministic, autonomous network
management agents can misbehave or deviate from expected operational boundaries.
Static AI guardrails—typically operating at the input/output or pre-action filter
level—are insufficient across the full operational lifecycle, as they often fail
to detect, interrupt, or recover from unanticipated behaviors occurring at machine
speed.

This document defines the use cases for the Agent Observability, Intervention and Control{{ICON}}.
Specifically, it addresses three core pillars necessary for safe autonomous network management:

* Continuous Observability: Capturing real-time visibility into agent reasoning, state, and operational behavior.

* Runtime Intervention: Enabling human operators to step in when an agent deviates from intent (e.g., via agent
  intervention, rollback to a last known safe state, or immediate termination).

* Dynamic Control: Governing and constraining what an agent is permitted to do both before and during action execution.

## Key Operational Challenges

Based on initial use case analysis across AI-assisted and multi-agent network workflows, the ICON effort identifies
the following key gaps in existing operational tooling:

* Limited Decision Transparency: Insufficient visibility into the step-by-step planning, tool selection, and reasoning
  processes of autonomous agents.

* Unclear Accountability: Difficulty attributing specific network state changes or faults to a particular agent
  instance, sub-agent, or delegating human operator.

* Lack of Standardized Benchmarking: Absence of common metrics and evaluation criteria to reliably assess agent
  safety, reliability, and boundary compliance.

* Insufficient Oversight of Long-Running Workflows: Inadequate mechanisms for human operators to track and supervise
  multi-step, asynchronous, or long-lived autonomous workflows.

* Missing Intervention Primitives: Lack of standardized rollback and termination commands, as well as a dedicated
  bidirectional interaction channel between human operators and network management agents.

## Relationship to Other IETF and IRTF Work

This document aligns with the ICON initiative {{ICON}}
* introduced during an IETF 126 side meeting—and complements ongoing discussions on the AINETOPS mailing list.

To maintain a focused scope, several adjacent problem areas are explicitly excluded from ICON and are instead addressed by related efforts:

* Agent Discovery, Trust, and Authorization: Covered by the DAWN WG activity.

* Agent-to-Agent Communication: Covered by the AGENTPROTO WG activity.

* Agent Use of Delegation and Interaction Traceability: Covered by the AUDIT BOF activity

* Agent-to-Agent and Agent to Controller communication for Intent based management: Covered by the AINETOPS activity

## Scope

This document describes use cases and identifies associated
requirements.  It is intended to scope, ground, and prioritize
subsequent normative work, such as Data models, protocol
extensions, and operational guidance, rather than to serve as a
standalone endpoint.

The specification of AI and ML algorithms, AI model architectures, and
training methodologies is out of scope for this document.  The use
cases and requirements described here are intentionally agnostic to
any particular AI technique or implementation.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

The following terms are used in this document:

* AI:
: Artificial Intelligence aims to create systems capable of performing
tasks that typically require human intelligence, such as understanding
natural language, recognizing patterns, and making decisions.


# ICON Use-cases

{Editor's note: This is a work in progress. More use cases will be added, and existing ones will be revised.}

This section explores scenarios and use cases for applying ICON technology in network
operations, focusing on their architectural, procedural, and protocol-level requirements.  Each use case
highlights how ICON can be leveraged to address non-deterministic challenges in network operation, while
identifying the relevant IETF protocols, interfaces, and data models that are evolved or need enhancement.

For every use case described, the following dimensions are examined to provide a comprehensive understanding
of its implications and requirements.

* Architecture: The high-level architecture necessary to support the use case, including control-plane and
                enforcement-plane interactions, as well as integration points for Agent-driven systems.

* Interfaces and APIs: The key interfaces between Agent driven systems and Agent Supervisory system, including management APIs
                        (e.g., Policy interface) and Agent Observability interfaces.

* Protocols: IETF protocols involved in enabling the use case, and potential extensions to existing protocols
             to accommodate Agent-driven operations.

* Data Models: The data models required to represent agent internal states, execution paths, and Performance and Behavioral Drift.

* Processes and Procedures: Workflow considerations for integrating AI systems into existing operational practices,
                            including observability, evaluation, intervention and control.

* Alignment with IETF Standards: Analysis of how existing IETF standards can be leveraged or extended to support the
                                 use cases.

##  AI-Driven Policy Enforcement and Compliance Evaluation using AI Guardrail

This use case leverages Network Change AI Agent to automate the enforcement of network policies and
auditing of compliance with regulatory standards,ethical, and organizational boundaries and internal
guidelines. By continuously monitoring network Change AI Agent Behavior, AI Guardrail ensures that policies
are consistently applied and compliance requirements are met. This use case addresses both single-layer
(e.g., IP) and multi-layer (e.g., IP over optical) scenarios, as well as cross-domain environments.

The AI Guardrail system analyzes real-time telemetry (e.g., trace, logs, metrics, audit information),
historical data, and external inputs (e.g., regulatory updates, threat intelligence) to enforce
policies and audit compliance. For example, AI Guardrail can detect unauthorized changes to firewall
rules, enforce encryption standards for sensitive data, or ensure that network configurations align with
policy/compliance requirements such as GDPR requirements. If violations are detected, AI Guardrail can
automatically remediate issues or alert operators for manual intervention. AI Guardrails generally operate
at three distinct operational levels to enforce policy and ensure :

- Input Guardrails (Prompt Shielding)

  - Goal: Detect and block malicious user behavior from the intent request before it reaches the network AI Agent.

  - Key Enforcements: Preventing prompt injections, filtering out Personally Identifiable Information (PII),
                      blocking hate speech, and stopping jailbreak attempts.

- Output Guardrails (Response Validation)

  - Goal: Verify that the generated configurations or policy is accurate, compliant, and safe for the end-user.

  - Key Enforcements: Preventing hallucinations (fact-checking against internal knowledge bases), blocking
                      toxic or biased outputs, and ensuring intellectual property (IP) compliance.

- Continuous Auditing (Logging & Analytics)

  - Goal: Provide a transparent audit trail for compliance officers and regulators.

  - Key Enforcements: Maintaining detailed logs of inputs, safety violations, system interventions, and
                      Agent Behavior drift over time.

~~~~

  +---------------------+
  |  External&Internal  |          +-----------------+
  |  Policy/Knowledge   |          |                 |
  |   (GDPR, Threat     |          |   AI Guardrail  |
  |       Model)        |          |    Assistant    |
  +--------+------------+          |                 |
           |              Evaluation                 |
  +--------V------------+  Report  |  +------------+ |
  |  Agent Evalation    |---------->  |ICON Control| |
  |     Process         |          |  +------------+ |
  |  (Compliance&       |          |  +------------+ |
  |   Drift)            |          |  |   ICON     | |
  +--------+------------+          |  |Intervention| |
           |                       |  +------------+ |
  +--------+------------+          |                 |
  | ICON Observability  |          |                 |
  |     Process         |          +-----------------+
  |(Continuous Logging) |                |Automaated or
  +--------+------------+                |Human Triggered
           |                             |Control&Intervention
 +---------|-----------------------------V---------------------+
 |         |       Agent Enforcement Plane                     |
 |         |                                                   |
 | +-------+-------+   +------------+       +----------------+ |
 | |Input Guardrail|   |  Domain    |       |Output Guardrail| |
 | |(Prompt Shield,|   |  Specific  |       |(Config&Scope   | |
 | | PII, Authz)   |   |  Network   |       | Validation PEP | |
 | +---------------+   |Change Agent|       +-----|----------+ |
 |                     +------------+             |            |
 +------------------------------------------------|------------+
                                    +-------------V---------+
                                    |     Packet/Optical    |
                                    |      Controller       |
                                    +-----------------------+
                                              |
                                    +---------V------------+
                                    |  IP/Optical Network  |
                                    +----------------------+
~~~~


## Agent Failure Detection and Incremental Improvement with AI Guardrail Support

Network active and reactive assurance, both at the single- layer (IP
or Optical) and multi-layer (IP over Optical), are critical
components in maintaining the health and stability of modern IP,
Optical, and IPoDWDM networks.  This process involves the
identification and resolution of network issues as they arise,
ensuring that any disruptions or degradations are promptly addressed.
By employing AINetOps techniques, network engineers can quickly
pinpoint the root cause of problems, whether they originate in the IP
layer, the optical layer, or across both.  This reactive approach is
essential for minimizing downtime and maintaining the quality of
service expected by network users.

In single-layer troubleshooting, the focus is on isolating and
resolving issues within a specific layer of the network.  Multi-layer
troubleshooting, on the other hand, requires a more integrated
approach, as it involves identifying and resolving issues that span
across multiple layers of the network.  This could include problems
where an issue in the optical layer affects the IP layer.

In active assurance, network faults have already occurred.  These
faults may include impairments such as optical fiber
cuts, IP packet drops, IP link latency issues, or Threshold Crossing
Alarms (TCA), among others.

As illustrated in Figure 3, active assurance assumes that a fault
occurs in the IP/Optical network (Step A) and is subsequently
detected automatically by higher-layer controllers (Step B). These
controllers may employ detection methods that include monitoring
alarms, analyzing performance telemetry data, or processing customer
reports indicating service disruptions. To initiate troubleshooting,
the detection logic launches the AIOps-Assistant, which serves as the
front-end interface for AINetOps (Step C).  The assistant then utilizes
the backend assurance and troubleshooting mechanisms, leveraging a
Gen-AI multi-agent framework.  In Step D, a dynamic workflow is executed
to diagnose the issue and identify potential root causes.  Optionally,
at Step E, the Gen-AI dynamic workflow can recommend remedial actions
to resolve the issue and implement these actions in a closed-loop fashion,
ensuring automated network recovery. In Step F, higher-layer controllers
as Agent Fabric Gateway Collect log, trace, metric information and report
them to the Observabiltiy process to establish Agent behavior visibility.
In step G, these information will be further fed into evaluation process
to identify operational anomalies or performance drifts. In Step H,
these operational anomalies and performance drifts will be captured
by AI Guardrail Assistant, so that human operator can use captured information
and AI Guardrial Assitant to check and validate user input,tools invocation,
agent output, interrupt, and rollover from unanticipated behaviors.

~~~~
+------------+   +-------------------+
|    AIOps   |(C)|  Domain Specific  | (I)|------------+
| Assistant  +--->  Network Agent    <----|AI Guardrail|
+--^---------+   |    (D)            |    | Assistant  |
   |             +---------------^---+    +---^--------+
   |                    |        |            |(H)
   |                    |        |      +-----+------+
   |                    |        |      | Evaluation |
   |                    |(E)     |      | Process    |
   | (B)                |        |      +-----^------+
   |                    |        |            |(G)
   |            +-------v-------+|            |
   |            |   P-PNC(s),   || (F)  +-----+--------+
   +------------+   O-PNC(s),   |+----->|Observability |
                |   MDSC        |       |   Process    |
                +-------^-------+       +--------------+
                        |(A)
                        |
              +---------+------------+
              |                      |
              | IP/Optical Network   |
              |                      |
              +----------------------+

Legend:
(A) A fault happened in the network (e.g., Fiber cut, IP packet drop,
    TCA crossing etc.)
(B) The higher layer Controller notifies Operator
(C) To start troubleshooting, AIOps-Assistant starts automatically
(D) Start troubleshooting using Gen-AI multi-agent dynamic workflow
(E) Optional remedial actions
(F) Telemetry for agent behavior visibility
(G) Evaluate operational anomalies or performance drifts
(H) The Agent management plane notifies Human Operator
(I) The human Operator uses AI guardrail Assistant to intervene or
     control Network Agent.
~~~~
{: #assurance-guardrail title=" Multi-layer Active Assurance Using Network Agent and AI Guardrail" artwork-align="center"}

##   Network Anomaly Detection with AI Guardrail Support

Network anomaly detection is a critical component of modern network
security and management, aimed at identifying deviations from normal
network behavior that may indicate potential threats or operational
issues.  With the increasing complexity of networks and the growing
sophistication of cyber threats, traditional rule-based detection
methods are often insufficient.  The integration of machine learning techniques
into network anomaly detection system offers a more
dynamic and adaptive approach to detecting anomalies in real-time.
The lifecycle of a network anomaly can be articulated in three
stages, structured as a loop: Detection, Validation, Refinement.
The Network Anomaly Detection stage is performed by the network anomaly
detection Agent while Network Anomaly Validation and refinement is performed by Agent
Observability module and AI Guardrail Assistant. The Network Anomaly
Detection stage is about the continuous monitoring of the network
through Network Telemetry {{?RFC9232}} and the identification of Symptoms.
The key objective for the validation and refinement stage is clearly to decide if
the detected Symptoms are signaling a real problem (a.k.a. requires
action) or if they are to be treated as false positives (a.k.a.
suppressing the alarm),perform detailed postmortem analysis of Problems
with the objective to identify useful adjustments to the prevention and detection
mechanisms.

After the adjustments are generated, it will be sent to AI Guardrail
Assistant and the AI Guardrail  Assistant apply adjustments to the Network
Anomaly Detection Agent, the cycle starts again. Alternatively,  Any
remediation action flagged as "high-impact" by the Network Anomaly Detection
Agent is put into a correction queue and escalated to AI Guardrail Assistant,
requiring manual administrative approval via an external management console
before execution. If consecutive-point monitoring in the Agent Observability
Module flags that the AI baseline has drifted or been poisoned by bad telemetry,
the AI guardrail can switch the network back to traditional, static
threshold-based detection.

~~~~
+----------------------------+
|     Agent Observability    |(D)Optimization
|+----------+   +----------+ |
||  Network |   | Network  | |       +------------+
||  Anomaly +---> Anomaly  |<+------->AI Guardrail|
||Validation|   |Refinement| |       | Assistant  |
|+-----^----+   +----------+ |       +----^-------+
+------+---------------------+            |
       |                                (E)Invention&
       |(C)Evaluation                     |  Control
       |  &Refinement    +----------------V--+
       +-----------------+                   |
                         |  Network Anomaly (B)Network Policy
           +-----------> |  Detection Agent  |-----------+
           | A)Network   |                   |           |
           | Telemetry   +-------------------+           |
           |                                             |
+----------+---------------------------------------------+--------+
| +--------|----------+       MCP Server      +----------|------+ |
| |                   |                       |                 | |
| |  Data Collection  |                       |    Response     | |
| |      Layer        |<------|       |-------|      Layer      | |
| |                   |       |       |       |                 | |
| +-------------------+       |       |       +-----------------+ |
+-----------------------------+-------+---------------------------+
            Southbound API    |       | Southbound API
 (NETCONF, IPFIX,BGP-LS, etc) |       v (NETCONF, PCEP, BGP, etc)
                      +-------------------+
                      |  Network Devices  |
                      | (Routers, Switches|
                      | Endpoints, etc.)  |
                      +-------------------+

Legend:
(A) Network Telemetry Information Collection
(B) Resolve the problem with the Network Policy
(C) Evaluate the network anomalies and identify useful adjustments
(D) Generate adjustments to the Network Anomaly Detection Agent
(E) AI Guardrail Assistant optimizes the Detection Agent based on
    Adjustment policy or Detection Agent requests Human-in-the-Loop
    Escalation from AI Guardrail Assistant

~~~~
{: #fault-guardrail title="Network anomaly detection optimization using AI Guardrail" artwork-align="center"}


## Agentic AI-Driven Resilience Testing using AI Guardrail

This use case leverages AI to design and execute fault injection
scenarios that test the resilience of IP/optical networks under
simulated failure conditions.  By proactively introducing controlled
disruptions-such as packet drops, latency spikes, or optical signal
degradation- AI Guardrail system assesses the network Agent 's ability to detect, respond to,
and recover from faults.  This approach enhances network robustness
by identifying weaknesses and validating automated recovery
mechanisms before real failures occur, addressing both single-layer
(IP or optical) and multi-layer (IP over optical) scenarios.

The Fault management AI Agent analyzes historical failure data (e.g., fiber cuts,
equipment outages), real-time telemetry (e.g., latency, BER), and
external factors (e.g., weather events, traffic surges) to model
probable failure points.  It then trigger AI Fault Inject Engine to
inject faults, monitors the network's response, and refines recovery
strategies, potentially in a closed-loop manner.  For example, an Fault management AI Agent
might predict a high-risk optical link based on trending attenuation, simulate a fiber
cut, and evaluate whether IP-layer rerouting maintains SLAs.  If
recovery is suboptimal, it suggests adjustments (e.g., updating TE
policies) and retests. And then Network Agent Behavior related to Tools Excution, Reason
can be collected and report to the AI Guardrail. The AI Guardrail can use Evaluate process
to Evaluate how well the Fault management Network Agent are run to support Network resilience test.

~~~~
            +--------------------------------------+
            |Network Management AI Guardrail       |
            |    +--------------+    +-----------+ |
            |    | Observability|(E) | Evaluation| |
            |    |    Process   +---->  Process  | |
            |    +---^----------+    +-----------+ |
            +--------|-----------------------------+
                 (D) |
               |----------------------------|
 +---------+   |      Fault Management      |
 |AI Fault |   |      Network Agent         |
 |Injection|   |----------------------------|
 | Engine  |         ^                |
 +----+----+     (B) |                | (C)
      |              |                v
      |  |-----------------------------------------|
      |  |  packet controller (P-PNC),             |
      |  |  optical controller (O-PNC),            |
      |  |  and/or higher layer controllers (MDSC) |
  (A) |  |-----------------------------------------|
      |                      ^
      |                  (B) |
      |                      |
  +---V---------------------------------------------------+
  |                                                       |
  |                    IP/Optical Network                 |
  |                                                       |
  +-------------------------------------------------------+

Legend
(A) Fault injection commands (e.g., disable link, drop packets, degrade signal)
(B) Telemetry feedback (e.g., latency, packet loss, BER)
(C)  Recovery actions (e.g., reroute traffic, adjust optical parameters)
(D) Agent Telemetry Collection (e.g., tool invoking success rate, Task Success rate)
(E) Agent Resilience Test Performance Evaluation

~~~~
{: #resilience-guardrail title="Agentic AI-Driven Resilience Testing using AI Guardrail" artwork-align="center"}


# Security Considerations

To be discussed in future versions of this document.

--- back

# IANA Considerations

This document has no IANA actions.

# Acknowledgments
{:numbered="false"}

This work has benefited from several discussions at the IETF and the
AI4NETWORK Side Meetings.
