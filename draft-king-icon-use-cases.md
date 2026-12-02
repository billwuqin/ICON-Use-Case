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

Agent Event Notifications (ICON Observability): 
* The agent exports reasoning traces, tool-call logs, and baseline drift metrics to the Observability Collector.

Failure Evaluation & Attribution: 
* The Failure Detector and Attribution Engine identify false positives or misclassifications and generate updates to the cause-and-failure mapping table.

ICON Control & Intervention:
  - Control: Pushes updated cause-and-failure mapping tables and sensitivity bounds to improve the agent incrementally.
  - Intervention: Intercepts high-impact remediations or baseline drift at the MCP Server/Gateway, halting execution or switching back to static thresholds.

Human-on-the-Loop Escalation: 

* Queues high-impact remediation actions for manual operator approval via the external management console before execution.

~~~~
    +------------------------------+           +---------+
    |                  +--------+  |           | Human   |
    |                  | Agent  |  |           |Operators|
    |                  |Failure |  |           +----^----+
    | +-------------+  +--------+  |                |
    | |Observability|              |                |
    | | Collector   |              |        +-------|---------+
    | +------^------+ +----------+ |        |  AI Guardrail   |
    |        |        |  Agent   | |        |   Assistant     |
    |        |        |Attribute | |        | +-------------+ |
    |        |        |  Engine  | |        | |ICON Control | |
    |        |        +----------+ |        | +-------------+ |
    +----------------------+-------+        | |    ICON     | |
             |Agent Event  | Optimization   | |Intervention | |
             |Notification +----------------> +-------------+ |
             |(Trace,Drift)                 +--------+--------+
             |                            Control&Intervention
  +----------|---------------------------------------V---------+
  |          |     +--------------------------------+          |
  |          |     | Network Domain Agent           |          |
  |          |     |(e.g.,Fault Agent, Optimization |          |
  |          |     | Agent, Change Agent, TE Agent) |          |
  |          |     +--------------------------------+          |
  |          |                                                 |
  |          |                                                 |
  |          |     +-------------------------------+           |
  |          |     |                               |           |
  |          |     |      Agent Gateway            |           |
  |          +---+-+ (Agent Enforcement Plane)     |           |
  |                |                               |           |
  |                +-------------------------------+           |
  |                                                            |
  |+----------------------+              +-----------------+   |
  || Data Collection +ayer|              | Response Layer  |   |
  |+-----------------^----+              +---+-------------+   |
  +------------------|-----------------------|-----------------+
                  Network Telemetry          |Remediation
                 +---+-----------------------V-+(NETCONF, BGP,
                 |      Network Devices        | PCEP,etc)
                 | (Routers,Switches,Endpoints)|
                 +-----------------------------+
~~~~
{: #assurance-guardrail title="Agent Failure Detection and Incremental Improvement with AI Guardrail Support" artwork-align="center"}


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
