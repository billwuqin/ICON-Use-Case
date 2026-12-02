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

ABC

--- middle

# Introduction

AAA

## Background

Efficient and coordinated use of resources is paramount for maintaining
optimal performance and reliability of many network environments. The applicability
of Artificial Intelligence is well-established, and the use cases are outlined
in this document.

## Scope

   This document describes use cases and identifies associated
   requirements.  It is intended to scope, ground, and prioritize
   subsequent normative work, such as YANG data models, protocol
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

This section further expands Section 5 by exploring scenarios and use cases for applying AINetOps in network
operations, focusing on their architectural, procedural, and protocol-level requirements.  Each use case
highlights how AINetOps can be leveraged to address challenges in network management and optimization, while
identifying the relevant IETF protocols, interfaces, and data models that are evolved or need enhancement.

For every use case described, the following dimensions are examined to provide a comprehensive understanding
of its implications and requirements.

* Architecture: The high-level architecture necessary to support the use case, including control-plane and
                data-plane interactions, as well as integration points for AI-driven systems.

* Interfaces and APIs: The key interfaces between AI systems and network elements, including management APIs
                        (e.g., NETCONF, RESTCONF, gNMI) and telemetry interfaces.

* Protocols: IETF protocols involved in enabling the use case, and potential extensions to existing protocols
             to accommodate AI-driven operations.

* Data Models: The data models required to represent network state, telemetry, policies, and configurations.

* Processes and Procedures: Workflow considerations for integrating AI systems into existing operational practices,
                            including training, validation, and deployment.

* Alignment with IETF Standards: Analysis of how existing IETF standards can be leveraged or extended to support the
                                 use case.

##  Network Active Assurance with Network AI Agent and AI Guardrail Support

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

## AI-Driven Policy Enforcement and Compliance Auditing using AI Guardrail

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
         +-----------+       +-------------+
         | Evaluation+-------> AI Guardrail|
         | Process   |       |  Assistant  |
         +-----------+       +-------------+

               ^                |
           (B) |                | (C)
               |                v
     +------------------------------------+
     |     Domain Specific Network        |
     |            Change Agent            |
     |    (Policy Enforcement&Compliance) |
     +----------------^-------------------+
                   (A)|
  +-------------------v---------------------+
  |  packet controller (P-PNC),             |
  |  optical controller (O-PNC),            |
  |  and/or higher layer controllers (MDSC) |
  +-----------------------------------------+
                      ^
                 (A)  |
                      v
        +-----------------------------+
        |                             |
        |       IP/Optical Network    |
        |                             |
        +-----------------------------+

   Legend:
   (A) Policy enforcement commands (e.g., block traffic, adjust QoS)
   (B) Agent Observability Information Feedback
   (C) Compliance reports and alerts

~~~~
{: #audit-guardrail title="AI-Driven Policy Enforcement and Compliance Auditing using AI Guardrail" artwork-align="center"}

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

# Agent Observability, Intervention, and Control

   The considerations in this section are cross-cutting: they apply to
   several of the operational benefits and use cases described in this
   document rather than constituting a single use case.  In particular,
   closed-loop automation (Section 5.9), the Gen-AI multi-agent dynamic
   workflows of Section 6.1 and Section 6.2, the multi-agent
   architectures of Section 6.15, and the agentic networks described in
   Section 6.16.3 all rely on increasing levels of agent autonomy.
   Because AI-native operations may be non-deterministic, network
   management agents can misbehave or deviate from expected behavior.
   Static AI guardrails, operating at the input/output or pre-action
   filter level, are insufficient for the full operational lifecycle:
   they often cannot detect, interrupt, or recover from unanticipated
   behaviors occurring at machine speed.

   This section therefore addresses the continuous observability of
   network management agent behavior, the ability of human operators to
   intervene when an agent goes wrong (e.g., task suspension, rollback
   to a last known safe state, or termination), and the control of what
   an agent is permitted to do before and during action execution.  The
   ICON effort {{ICON}} is exploring the use cases, requirements, and
   solutions in this space; the key challenges identified include:

   *  Limited transparency in agent planning and decision-making.

   *  Difficulty attributing accountability to a specific agent entity
      or human.

   *  Lack of a standardized way to benchmark network management agents.

   *  Lack of human oversight of long-running autonomous workflows.

   *  Lack of rollback and termination commands, and of a bidirectional
      interaction channel between the human operator and the network
      management agent.

   The following aspects apply across the use cases identified above:

   *  Architecture

      Observability, evaluation, intervention, and control components
      attach to the agents introduced in the use cases above (e.g., the
      AIOps-Assistant front-end and the Gen-AI multi-agent dynamic
      workflows).  Agent behavior is captured as trajectory records:
      structured traces of the reasoning sequence, actions, and
      observations an agent follows to reach its conclusion.  A human
      oversight channel allows operators to monitor these records,
      inject policy, and take corrective action.

   *  Interfaces and APIs

      Two interoperability interfaces are identified: a telemetry
      interface carrying the traces, logs, and metrics that characterize
      agent behavior and operational state, and a human-agent
      interaction interface through which operators intervene in and
      control agent operation.

   *  Protocols

      Telemetry protocol extensions are needed for agent behavior
      observability.  Where possible, solutions should be built in a
      modular way using existing IETF protocols (e.g., NETCONF {{?RFC6241}}
      or RESTCONF {{?RFC8040}} for provisioning intervention and control
      policies), with protocol choices made only after the functional
      requirements have been agreed.  Coordination with the
      OpenTelemetry community is also anticipated.

   *  Data Models

      A common schema and information model for agent observability is a
      key gap: trace, log, and metric structures for agent behavior,
      trajectory records supporting auditability and accountability, and
      policy elements for intervention and for control.  Such models
      would complement the AI agent audit log and governance parameters
      proposed in {{?I-D.smith-opsawg-ai-network-governance}}.

   *  Processes and Procedures

      Human operators retain authority for monitoring, policy injection,
      emergency interruption, and corrective actions, consistent with
      the human-in-the-loop framework of {{?I-D.irtf-nmrg-llm-nm}}.
      Evaluation processes use trajectory records to assess how an agent
      solved a problem and whether it operated within its permitted
      boundaries.

   *  Alignment with IETF

      This work aligns with the ICON effort {{ICON}}, discussed at an IETF
      126 side meeting, and with the AINETOPS mailing list activity
      described in Section 1.2.  Agent discovery, trust and
      authorization, and agent-to-agent communication are explicitly out
      of scope of ICON; those aspects are addressed by the DAWN and
      AGENTPROTO activities discussed in Section 5.13.

# Security Considerations

To be discussed in future versions of this document.

--- back

# IANA Considerations

This document has no IANA actions.

# Acknowledgments
{:numbered="false"}

This work has benefited from several discussions at the IETF and the
AI4NETWORK Side Meetings.
