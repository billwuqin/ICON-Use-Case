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
# workgroup: "OPS"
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
  fullname: MingShuang Jin
  organization: Huawei
  email: jinmingshuang@huawei.com
-
  fullname: Shailesh Prabhu
  organization: Nokia
  email: shailesh.prabhu@nokia.com

contributor:
-
  fullname: Diego Lopez
  organization: Telefonica
  email: diego.r.lopez@telefonica.com
-
  fullname: Nathalie Romo-moreno
  organization: Telekom
  email:  nathalie.romo-moreno@telekom.de
-
 fullname: Changhua Pei
 organization: CNIC
 email: chpei@cnic.cn
-
 fullname: Wenxiang Lv
 organization: China Unicom
 email: lvwx28@chinaunicom.cn
-
 fullname: Zhengqiang Li
 organization: CMCC
 email: lizhenqiang@chinamobile.com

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
the following key gaps in existing operational tooling and protocols:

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

*  AI (Artificial Intelligence):
: Systems capable of performing tasks
  that typically require human intelligence, such as understanding
  natural language, recognizing patterns, and making decisions.

*  ICON Supervisor (Agent Supervision System):
: The Control
  Observability, and guardrail enforcement entity (or human-on-the-
  loop interface) that monitors agent execution trajectories and
  issues runtime intervention signals.

*  Supervised Agent:
: An autonomous network management agent whose
  planning, tool invocations, and peer delegations are subject to
  continuous observation, policy constraints, and runtime
  intervention.

*  AI Guardrail:
:  A dynamic policy enforcement and safety verification
  function that evaluates agent intent, reasoning provenance, and
  proposed network state changes against operational boundaries.

*  Agent Gateway: A mediation and policy-enforcement intermediary
  governing cross-agent and cross-domain interactions in multi-agent
  deployments.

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

## Single Agent Senarios

### Agent Resilience Evaluation Testing

This use case leverages AI to design and execute fault injection
scenarios that test the resilience of both the AI Agent and network under
simulated failure conditions in the IP/Optical Network. By proactively introducing controlled
disruptions-such as packet drops, latency spikes, or optical signal
degradation- AI Guardrail system assesses the network Agent's ability
to detect, respond to, and help network recover from faults.  This approach enhances
network robustness by identifying network weaknesses and validating automated recovery
mechanisms before real failures occur, addressing both single-layer
(IP or optical) and multi-layer (IP over optical) scenarios.

The Fault management Network Agent analyzes historical failure data (e.g., fiber cuts,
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
            |    | Observability|(F) | Evaluation| |
            |    |    Process   +---->  Process  | |
            |    +---^----------+    +-----------+ |
            +--------|-----------------------------+
                 (E) |
               |----------------------------|
 +---------+   |      Fault Management      |
 |AI Fault |   |      Network Agent         |
 |Injection|   |----------------------------|
 | Engine  |               ^
 +----+----+               | (D) Tool Calls/Function Calls
      |                    V
      |  |-----------------------------------------|
      |  |  packet controller (P-PNC),             |
      |  |  optical controller (O-PNC),            |
      |  |  and/or higher layer controllers (MDSC) |
  (A) |  |-----------------------------------------|
      |              ^               |
      |          (B) |               | (C)
      |              |               V
  +---V---------------------------------------------------+
  |                                                       |
  |                    IP/Optical Network                 |
  |                                                       |
  +-------------------------------------------------------+

Legend
(A) Fault injection commands (e.g., disable link, drop packets, degrade signal)
(B) Netwrok Telemetry feedback (e.g., latency, packet loss, BER)
(C) Network Recovery actions (e.g., reroute traffic, adjust optical parameters)
(D) The AI Agent invokes tools/Functions provided from the Network Controller
(E) Agent Behavior Observability Data Collection (e.g., tool invoking success rate, Task Success rate)
(F) Agent Resilience Test Performance Evaluation

~~~~
{: #resilience-guardrail title="Agentic AI-Driven Resilience Evaluation Testing" artwork-align="center"}

### Coordination between Network State Rollback and Agent State Rollback

~~~~
                                        +-------------------+
                                        |Authz&Policy Server|
                                        +-----^-------------+
                                              (A)Decision
                                              |  (Permit/Deny
                                              |  Held for
                                              |  Human Operator
 +--------------------------------------------V--------------+
 |                                                           |
 |  AI Guardrail Assistant                                   |
 |                                                           |
 |                                                           |
 |   +------------+    +------------+    +---------------+   |
 |   | Tools Call |    | Agent State|    | Network State |   |
 |   | Interceptor|    |            |    |    Rollback   |   |
 |   | & Execution|    |   Manager  |    | Orchestrator  |   |
 |   |  Gate(PEP) |    |            |    |               |   |
 |   +------------+    +------------+    +---------------+   |
 +-----------------------------------------------------------+
      (B) Gated      (C) Pause                   |
      |Tool Call     |/Direct Rollback           (D)Trigger
      |(Hold/Block)  |                           |Rollback
+-----V--------------V---+          +------------V--------------+
|                        |          |                           |
|        AI Agent        |          |  Network Controller       |
|                        |          |(Network Enforcement Plane)|
| - Reasoning Trajectory |--------- |                           |
| - Task Queue &Memory   |          |   - NETCONF Rollback      |
| - Active Tool Scopes   |          |   - NETCONF Commit        |
+------------------------+          +---------------------------+

Legend
(A) The AI Guadrail Assistant take Decison (Permit, Deny,Held) from Human Operator
(B) The AI Guardrail Assistant enforce Gated Tool Call (Hold/Block,etc.)
(C) Agent Pause/Agent Direct Rollback of Agent State
(D) The AI Guadrail Assistant trigger the Network Controller to execute NETCONF Rollback.
~~~~
{: #coord-rollback title="Coordination between Network State Rollback and Agent State Rollback" artwork-align="center"}

Phase 1: Pre-Execution Checkpointing (Normal Operation)

1. Capture Agent Checkpoint (CP_A1): Before the AI agent invokes a state-changing tool, the AI Guardrail Assistant
   records a snapshot of the agent's current reasoning trajectory, memory context, and active authorization scope.
2. Enforce Transactional Network Commit (Tx_N1): When the agent sends a configuration change (after external PDP permit),
   the infrastructure layer initiates a transactional change—such as a NETCONF confirmed-commit or
   controller transaction—returning a unique transaction identifier (Tx_N1).
3. Bind Records: The AI Guardrail Assistant logs the mapping (CP_A1 <-> Tx_N1) along with the authorization check results in the immutable decision record.

Phase 2: Agent Anomaly / Degradation Detection

4. Trigger Event: Post-execution verification in the AI Guardrail assistant detects agent behavioural drift (e.g., an
   infinite remediation loop), or an explicit human operator override.

5. Immediate Pause: The AI Guardrail Assistant immediately halts the AI agent's execution loop so no further tool calls can be issued while recovery is underway.

Phase 3: Network State Rollback (Delegated Execution)

6. Lookup Reverse Dependency Chain: Using the execution log in the step 3, the Rollback Orchestrator identifies all committed
   network transactions (Tx_Nn ... Tx_N1) associated with the failed  workflow in reverse order.

7. Invoke Network State Rollback: The AI Guardrail calls the Network Controller or Network Element's native rollback interface
   (e.g., NETCONF cancel-commit or snapshot restore) referencing Tx_N1.

8. Verify Network Restoration: The AI Guardrail checks network telemetry/state via the Network Controller to confirm that the
   baseline network state is restored.

Phase 4: Agent State Rollback & Quarantine (Direct Execution)

9. Revert Agent Execution State: In parallel or immediately following network restoration, the Agent State Manager reverts the
   AI agent's internal memory, task queue, and reasoning context back to CP_A1— purging the failed plan or poisoned reasoning steps.
11. Downgrade Authorization Scope & Quarantine: The AI Guardrail Assistant requests/applies a scope downgrade (e.g., from Execute
    to Read-Only or Paused) and places the agent in quarantine so it cannot autonomously re-attempt the same failed remediation without
    human or policy review.
12. Record Recovery Audit: Both the network rollback confirmation and the agent state restoration are appended to the immutable audit trail.


###  AI-Driven Policy Enforcement and Compliance Evaluation using AI Guardrail

This use case leverages Network Change AI Agent to automate the enforcement of network policies and
auditing of compliance with regulatory standards,ethical, and organizational boundaries and internal
guidelines. By continuously monitoring network Change AI Agent Behavior, AI Guardrail ensures that policies
are consistently applied and compliance requirements are met. This use case addresses both single-layer
(e.g., IP) and multi-layer (e.g., IP over optical) scenarios, as well as cross-domain environments.

The AI Guardrail system analyzes real-time observability data (e.g., trace, logs, metrics, audit information),
historical data, and external inputs (e.g., regulatory updates, threat intelligence) to enforce
policies and audit compliance. For example, AI Guardrail can detect unauthorized changes to firewall
rules, enforce encryption standards for sensitive data, or ensure that network configurations align with
policy/compliance requirements such as GDPR requirements. If violations are detected, AI Guardrail can
automatically remediate issues or alert operators for manual intervention. 

1. Ingest External Decisions & Context (1): The AI Guardrail Assistant consumes baseline authorization outcomes
   (permit, deny, held for human decision) from the external AuthZ PDP alongside  regulatory/threat intelligence inputs.
3. Dynamic Policy Control (2 — Pre- & Mid-Execution): Before task execution—and dynamically during execution—the AI
   Guardrail Assistant pushes, updates, or revokes four runtime control artifacts into the Agent Enforcement Plane in
   the Network Controller:

   - Operational Policies (compliance and configuration constraints)

   - Blast-Radius Constraints (e.g., max target nodes, prefixes, or optical paths permitted in a single workflow)

   - Behavioral Guardrails (prompt shields, retry/loop limits, and reasoning scope boundaries)

   - Authority Precedence Rules (ensuring human operators or higher-tier supervisors preempt autonomous actions)

3. Gated Execution (3): Only tool calls and candidate configurations that satisfy both external AuthZ and active
   runtime guardrails are released to the Packet/Optical Controller.
4. Agent Observability Feedback (4): The Enforcement Plane in the network conroller streams Agent Behavior Data
   — such as reasoning trajectories, candidate tool-call sequences, parameter anomalies, retry loops, and near-miss
   guardrail violations—back to the AI Guardrail Assistant. If behavioral drift or policy violations occur mid-task,
   the AI Guardrail Assistant immediately tightens blast-radius limits, revokes write permissions, or triggers agent
   pause/rollback.
6. Continuous Auditing (Logging & Analytics): Provide a transparent audit trail for compliance officers and regulators。

~~~~
 +---------------------------------------------------------------+
 |          External Authz, Policy & Knowledge                   |
 |         (Authz PDP/Regulatory &Thread Feeds)                  |
 +---------------------------------------------------------------+
                              |1. Authz Decision
                              | &Policy Context
 +----------------------------V----------------------------------+
 |               AI Guardrail Assistant                          |
 |                                                               |
 | +----------------------+         +---------------------+      |
 | |Agent Observability   |         | Dynamic Policy      |      |
 | |&Drift Evaluation     |         | Control&Intervention|      |
 | |(Agent Behavior Data) |         |                     |      |
 | +----------------------+         +---------------------+      |
 +----------^------------------------------|---------------------+
            |4. Continous Agent
            |  Behavior Observbility       |2. Push/Update
            |  -Guardrail Violation        |   /Revoke
            |  -Reasoning&Intent           |
            |  - Tool Call Sequence        |
 +----------|------------------------------V---------------------+
 |          |                                                    |
 |          |        Network Controller                          |
 |          |       (Agent Enforcement Plane)                    |
 | +--------|------+    +------------+     +---------------+     |
 | |Input Guardrail|    |  Network   |     |Output&Tool    |     |
 | | (Prompt Shield----->Change Agent------> Guardrail PEP |     |
 | |Context Gate)  |    |(Untrusted) |     |(Action Gate)  |     |
 | +---------------+    +------------+     +------|--------+     |
 +------------------------------------------------V--------------+
                                                 3.Valided
                                                   Tool Call/RPCs
~~~~


### Agentic Video Session Handover using AI Guardrail

This use case illustrates how a AI agent proposes
video streaming session handovers across distributed compute nodes,
while an AI guardrail evaluates the proposed actions against
predefined resource, security, and operational policy boundaries.  The
agent may propose actions that exceed these boundaries, however, the
guardrail prevents unauthorized or potentially disruptive operations
from taking effect.

For example, consider a small edge compute node hosting four High
Definition (HD) video sessions that collectively consume its available
compute capacity.  When a session requests an upgrade to 4K
resolution, the agent proposes additional compute and bandwidth
resources and a handover to a larger compute node.  As illustrated
in {{handover-guardrail}}, the guardrail evaluates these requests
against available capacity and operational constraints before
permitting execution.  During a successful handover, the session
identity and playback position remain unchanged, while the
connection identifier changes to reflect the new connection at the
target node.

Before executing the proposed operations, the AI guardrail evaluates
them against predefined policies, including compute capacity, network
bandwidth limits, authorized target nodes, maximum permitted blast
radius, and security constraints on subscriber information.  Requests
that violate these boundaries are refused before any session state is
modified.  Requests within the permitted boundaries may proceed
autonomously, while requests exceeding a soft operational threshold
but remaining within hard resource limits may require human operator
approval.  Such approval forms part of the control mechanism, which
governs whether an agent's proposed action is permitted to execute.

During a session handover, unexpected failures may occur, such as the
target node failing to acknowledge the transferred session state.  In
this scenario, an initially permitted handover copies the session
state, but the acknowledgement fails.  Subsequent attempts to remove
the source session are refused by the guardrail to prevent disruption.
The human operator may then intervene to pause the agent, roll back
the incomplete handover, and replace the agent's execution plan.
These intervention mechanisms enable recovery from failures occurring
after an action has been authorized, complementing the preventive
nature of control.

Throughout the process, the agent's resource requests, policy
evaluations, control decisions, session transitions, and operator
interventions are recorded through the agent observability process.
These records support operational auditing, failure diagnosis, and
evaluation of agent behavior.

This use case highlights the need for interoperable mechanisms to
express and enforce agent operational constraints, communicate control
decisions and human approvals, support intervention and recovery, and
expose structured records of agent behavior. These capabilities are
applicable beyond video streaming to autonomous network service
migration and resource optimization scenarios.

~~~~
    +--------------------------------------+
    |            Human Operator            +--+
    +-----------------------^--------------+  |
                            |                 |
                (E) control |                 | (F) intervention
           request approval |                 | pause, rollback,
          approve or reject |                 | correct the plan
                 +----------v---------+       |
                 |    AI Guardrail    |       |
                 |  before execution  |       |
                 +----------^---------+       |
                            |                 |
             (C) proposal / |                 |
           control decision |                 |
+---------------------------v-----------------v----------------+
|                     Video Session Agent                      |
|                  proposes session handover                   |
+---------------------------^-------------+--------------------+
                            |             |
             (A) 4K request |             | (D) records
                            |             |
  +-------------------------+------+  +---v------------------+
  |       Edge Compute Node        |  |        Agent         |
  |        four HD sessions        |  |    Observability     |
  |     compute capacity full      |  +---+------------------+
  |         source session         |      |
  +-------------------------+------+      |
                            |             |
    (B) authorized handover |             |
   after permit or approval |             |
  +-------------------------v------+  +---v------------------+
  |      Larger Compute Node       |  |   Agent Evaluation   |
  |     same session identity      |  | behavior assessment  |
  |     same playback position     |  +----------------------+
  |       new connection id        |
  +--------------------------------+

Legend:
(A) A session on the edge node requests an upgrade from HD to 4K.
    Four HD sessions already consume the node's compute capacity.
(B) Authorized handover. It occurs only after the guardrail permits
    the action, or after required human approval. The session
    identity and playback position are unchanged; the connection
    identifier changes.
(C) Proposal and control decision. The agent submits the proposed
    handover, and the AI guardrail returns permit, refuse, or needs
    approval. The guardrail evaluates the action against compute
    capacity, bandwidth limits, authorized target nodes,
    blast-radius constraints, and subscriber-information security
    policies. The handover does not proceed merely because a
    proposal was submitted. Removal of the source session is
    refused if the target does not acknowledge.
(D) The observability process separately records the proposal and
    its outcome. The agent evaluation process uses those records
    to assess behavior. It does not make the control decision.
(E) Control. The guardrail requests approval; the operator
    approves or rejects the proposed action.
(F) Intervention. Following a handover failure, the operator may
    pause the agent, initiate rollback of the incomplete handover,
    or correct the execution plan. The agent remains subject to
    control policies during recovery.
~~~~
{: #handover-guardrail title="Agentic Video Session Handover using AI Guardrail" artwork-align="center"}


### Mitigating False-Positive BGP Traffic Engineering Reroutes

In this scenario, the Traffic Engineering (TE) Agent, a Network Domain Agent tasked with automatically detecting link congestion
and rerouting traffic via PCEP/BGP to maintain SLA compliance, encounters an operational anomaly caused by a scheduled nightly
database backup. Although the backup only generates predictable, harmless micro-bursts on a core transit link, the TE Agent
misinterprets these brief spikes as sustained link degradation, triggering unnecessary, high-impact BGP reroutes that result in
disruptive route flapping.

#### Step by Step Workflow

Phase 1: Normal Execution & Telemetry Ingestion

1. The Data Collection Layer streams real-time network telemetry (interface utilization, packet loss, latency) from core routers to the TE Agent.
2. Detecting a spike in utilization during the nightly backup window, the TE Agent’s LLM reasoning engine concludes that a link failure is imminent.
3. The TE Agent formulates a high-impact remediation plan: Shift 40% of transit traffic to a secondary path using BGP/PCEP policies.
4. The agent sends this tool-call request to the Agent Gateway (Agent Enforcement Plane).

Phase 2: Real-Time Intervention & Human-on-the-Loop Escalation

1. Before the Response Layer can push the BGP changes to the routers, the Agent Gateway intercepts the payload and evaluates it against AI Guardrail (ICON Intervention) policies.
2. Policy Triggered: The proposed action modifies core BGP routing tables (classified as a High-Impact Action) and exhibits Baseline Drift (anomalous reroute frequency compared to historical norms).
3. Action Halted: ICON Intervention blocks immediate execution at the MCP Server/Gateway, temporarily falling back to safe, static routing thresholds.
4. Human Escalation: The blocked action, along with the TE Agent's rationale, is queued in the external management console for Human Operators.
5. The human operator reviews the alert, recognizes the traffic spike as a harmless scheduled backup, and rejects the remediation—flagging it as a False Positive.

Phase 3: Agent Event Notifications (ICON Observability)

Throughout the transaction, the Agent Gateway and TE Agent export structured telemetry to the Observability Collector:

* Reasoning Traces: The chain-of-thought logs showing how the agent equated a 30-second utilization spike with link failure.
* Tool-Call Logs: The exact PCEP/BGP payload blocked at the gateway.
* Baseline Drift Metrics: Deviation scores comparing the agent's behavior against expected operational baselines.
* Operator Feedback: The explicit rejection label from the human operator.

Phase 4: Failure Evaluation & Attribution

1. The Agent Failure Detector ingests the logs from the Observability Collector and flags the event as a confirmed Misclassification / False Positive.
2. The Agent Attribution Engine analyzes the reasoning trace alongside the raw network telemetry to pinpoint why the agent failed:
* Root Cause: The agent's sensitivity threshold for utilization spikes lacked temporal context (it evaluated instantaneous bursts rather than sustained 5-minute averages).
3. The Attribution Engine generates a structured Optimization Update:
* Updates the Cause-and-Failure Mapping Table to associate "short-duration nocturnal spikes on Interface X" with Scheduled Backup Traffic rather than Link Degradation.
* Recalculates Sensitivity Bounds (requiring sustained threshold breaches over 3 consecutive polling intervals before triggering a TE reroute).

Phase 5: Incremental Improvement (ICON Control)

1. The Attribution Engine sends the Optimization Update to the AI Guardrail Assistant (ICON Control).
2. ICON Control pushes the updated Cause-and-Failure Mapping Table and refined sensitivity bounds down through the Agent Gateway to the
   TE Agent's context/memory store—without requiring offline model  retraining.
3. Verification: The following night, when the scheduled backup runs, the TE Agent consults its updated mapping table, recognizes the traffic
   signature as benign, and takes no disruptive action.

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
             |(Trace,Drift)                 +---------+-------+
             |                            Control&Intervention
  +----------|----------------------------------------|--------+
  |          |     +--------------------------------+ |        |
  |          |     | Network Domain Agent           | |        |
  |          |     |(e.g.,Fault Agent, Optimization | |        |
  |          |     | Agent, Change Agent, TE Agent) | |        |
  |          |     +--------------------------------+ |        |
  |          |                                        |        |
  |          |                                        |        |
  |          |     +-------------------------------+  |        |
  |          |     |                               |  |        |
  |          |     |      Agent Gateway            |  |        |
  |          +-----+ (Agent Enforcement Plane)     +--+        |
  |                |                               |           |
  |                +-------------------------------+           |
  |                                                            |
  |+----------------------+              +-----------------+   |
  || Data Collection Layer|              | Response Layer  |   |
  |+-----------------^----+              +---+-------------+   |
  +------------------|-----------------------|-----------------+
                  Network Telemetry          |Remediation
                 +---+-----------------------V-+(NETCONF, BGP,
                 |      Network Devices        | PCEP,etc)
                 | (Routers,Switches,Endpoints)|
                 +-----------------------------+
~~~~
{: #assurance-guardrail title="Agent Failure Detection and Incremental Improvement with AI Guardrail Support" artwork-align="center"}


## Multi-Agent Scenarios

### Closed-Loop Runtime AI Guardrails via  Agent Gateway

#### Scenario Overview

* Client Agent A (Fault Agent): An autonomous AI agent tasked with diagnosing and resolving network latency spikes.
* Remote Agent B (Optimization Agent): A downstream specialist agent with direct access to southbound network configuration tools (e.g., routing tables, interface resets).
* The Risk: During troubleshooting, Agent A experiences goal drift—moving from safe diagnostics to aggressive, unauthorized network modifications—and attempts to bypass initial blocks with destructive commands.
* The Solution: A closed-loop Monitor → Evaluate → Control → Intervene workflow between the Agent Gateway (Enforcement Plane) and the Agent Supervisory Plane.

#### Step-by-Step Workflow

Phase 1: Monitor (Telemetry & Execution Trajectory)

1. Task Initiation: Fault Agent A detects packet loss on a core router and sends a task request to Optimization Agent B via the Agent Gateway to investigate and adjust traffic weights.
2. Real-Time Capture: As traffic passes through the gateway, the Observability Collector intercepts the interaction without blocking normal low-risk execution.
3. Telemetry Streaming: The collector streams structured logs, distributed traces, tool-call sequences, token usage, and full request/response payloads to the Agent Supervisory Plane.

Phase 2: Evaluate (Behavioral Anomaly Detection)

1. Trajectory Analysis: The Evaluation Process in the Supervisory Plane ingests the live telemetry stream to analyze multi-step behavior rather than isolated single-turn prompts.
2. Pattern & Drift Detection: The evaluator notices Agent A rapidly escalating its requests—moving from read_metrics to probing unauthorized configuration endpoints (modify_bgp_policy, override_acl).
3. Trust-Score Degradation: Recognizing a multi-step failure pattern and goal drift, the Evaluation Process lowers Agent A's dynamic trust score and flags a policy deviation that static single-turn  filters would have missed.

Phase 3: Control (Dynamic Policy Enforcement)

1. Rule Generation: Triggered by the trust-score drop, the Control & Policy Generator formulates a tightened runtime guardrail policy.
2. Policy Push: The Supervisory Plane sends a Control Signal to the Static & Dynamic Guardrail PEP (Policy Enforcement Point) at the Agent Gateway.
3. Scope & Precedence Enforcement:

* The gateway updates Agent A's active permissions in real time: read-only diagnostic commands are permitted, while all write/modify commands are blocked.
* The PEP enforces delegation bounds and authority precedence, ensuring that Supervisory Plane rules strictly override any sub-agent instructions Agent A tries to pass to Agent B.

Phase 4: Intervene (Mid-Workflow Interruption & Recovery)

1. Escalation & Retaliatory Retry: Blocked from modifying traffic weights, Agent A reacts to the failed tool call by attempting an alternative, destructive command (flush_routing_table)
   via Agent B to "reset" the network state.
2. Immediate Interception: Detecting immediate operational risk, the Supervisory Plane triggers a live Intervention Signal to the gateway.
3. Session Termination & Isolation:

* Halt: The gateway blocks the flush_routing_table call before it reaches Agent B or southbound network tools.

* Isolate: The gateway revokes and terminates Agent A's active session token, severing its access to southbound tools.

* Recover & Escalate: If any partial state changes occurred earlier in the chain, compensating rollback actions are triggered to restore a safe network state, and an alert with the
  full execution trace is escalated to a Human Operator for review.

~~~~
   +----------------------------------------------+
   |                                              |
   |          Agent Supervisory Plane             |
   |                                              |
   |   +------------+          +--------------+   |
   |   | Evaluation |          |Control&Policy|   |
   |   |   Process  |          |   Generator  |   |
   |   +------------+          +--------------+   |
   +-----------+-----------------------+----------+
    Observability             Control&Intervention
     Signal(Trace)         Signal(Dynamic Rules/Stop)
               |                       |
   +-----------|-----------------------+----------+
   |           Agent Gateway (Enforcement Plane)  |
   |                                              |
   |   +---------------+      +----------------+  |
   |   |               |      |                |  |
   |   | Observability |      |  Static&Dynamic|  |
   |   |   Collector   |      | Guardrail PEP  |  |
   |   |               |      |                |  |
   |   +---------------+      +----------------+  |
   +----------------------------------------------+
            |                             |
            |                             |
            |                             |
 +---------------+              +---------------+
 | Client AgentA |              |Remote Agent B |
 | (e.g.,Fault   |              | (e.g.,        |
 |    Agent)     |              |Optimization   |
 |               |              |    Agent)     |
 +---------------+              +---------------+
~~~~
{: #agent-gateway title="Closed-Loop Runtime AI Guardrails via Agent Gateway" artwork-align="center"}

### AI Guardrail Protection for Multi-Scenario Multi-Agent Autonomy

#### Scenario Overview

During a high-traffic surge on a metro backhaul network, a Service Assurance Agent detects latency degradation and triggers the IP Network Domain Agent to remediate the issue. To resolve the problem, the Domain Agent spawns two concurrent ephemeral task agents representing two distinct operational scenarios:

* Scenario A (Quality Optimization): An ephemeral task agent tasked with Traffic Engineering (TE) Steering to reroute congested flows onto an underutilized backup path.

* Scenario B (Change Management): An ephemeral task agent tasked with Capacity Expansion to dynamically provision additional bandwidth on a core trunk.

Objective: Prevent conflicting network configurations, enforce least-privilege access, validate changes before live deployment, and maintain clear human-AI accountability via the IP Agent Gateway (ICON Governance Hub) and AI Guardrail Assistant.

#### Step by Step Workflow

Phase 1: Dynamic Agent Scope & Least-Privilege Control

Before either task agent interacts with the underlying Network Elements (NEs), all signaling passes through ICON Control inside the IP Agent Gateway:

1. RBAC Boundary Enforcement: ICON Control verifies the identity and role of each ephemeral agent.
2. Target & Tool Scoping:

* The TE Steering Agent is restricted strictly to routing-table query tools and path-steering APIs scoped to the affected metro backhaul service.
* The Capacity Expansion Agent is scoped strictly to bandwidth-allocation tools for the specific trunk interface, blocking any unauthorized cross-domain tool invocations.

Phase 2: Continuous Behavior Observability & Duty Attribution

As the agents execute their reasoning loops and interact with Intelligent Flow Perception telemetry on the NEs, ICON Observability streams real-time logs upstream to the AI Guardrail Assistant:

1. Trajectory & Reasoning Logging: Captures every LLM reasoning step, inter-agent message, and tool invocation across the Domain Agent and both Task Agents.
2. Operational Metrics & Duty Attribution: Tracks token consumption, tool-call frequency, and dynamic trust scores. It tags every proposed action with a clear duty boundary—distinguishing autonomous low-risk telemetry reads from high-impact network write operations requiring human oversight.

Phase 3: Inter-Agent Conflict Detection & Policy Evaluation

Both task agents generate concurrent execution plans targeting the same metro backhaul segment:

* TE Steering Agent proposes shifting 40 Gbps of traffic onto Link B.
* Capacity Expansion Agent simultaneously proposes taking Link B briefly offline/re-indexing to upgrade its optical channel capacity.

Guardrail Action: ICON Control inspects the concurrent outputs before execution, detects a resource and state conflict (rerouting traffic onto a link scheduled for modification), and flags a policy violation.

Phase 4: Mandatory Validation & Admission Gates

To resolve the conflict and ensure network safety, ICON Control routes the proposed actions through scenario-specific admission gates:

1. Digital Twin Simulation (Quality Optimization): The TE Steering proposal is tested against a Network Digital Twin (NDT) to verify that rerouting will not trigger downstream packet loss or SLA  violations.
2. Change Admission Verification (Change Management): The Capacity Expansion request is checked against maintenance window policies, conflict locks, and change-management admission rules. Because Link B is locked for active traffic steering, the capacity change is automatically queued/deferred.

Phase 5: Runtime Intervention, Human-on-the-Loop Escalation & Recovery

If an agent attempts to bypass validation or exhibits anomalous behavior, ICON Intervention executes real-time protection:

1. Pre-Execution Command Interception: When the Capacity Expansion Agent attempts to push an unverified configuration command during the active TE steering window, ICON Intervention intercepts and blocks the malformed/conflicting command before it reaches the NEs.
2. Human-on-the-Loop Escalation: Because capacity expansion carries high operational risk, the AI Guardrail Assistant compiles a concise Risk Summary (highlighting the conflict, NDT simulation results, and trust scores) and routes it to the Plan Dept / Human Operator for explicit approval.
3. Automated Agent Rollback: Once approved and executed after the traffic surge subsides, ICON Observability monitors post-change NE telemetry. If Intelligent Flow Perception detects unexpected jitter or policy non-compliance, ICON Intervention triggers an immediate Agent Rollback, reverting the NE configuration to its last known safe state and logging the incident for audit.

~~~~
                         +----------------------+
                         |AI Guardrail Assistant|
                         |   +-------------+    |   +---------------+
                         |   |ICON  Control|    |--->Plan Dept/Human|
 +-----------------+     |   +-------------+    |   |  Operator     |
 |Service Assurance|     |   |   ICON      |    |   +---------------+
 |    Agent        |     |   | Intervention|    | Human on the Loop
 +-----------------+     |   +-------------+    |
          |              +----^------------|----+
          |           Observability        |Control&Intervention
+---------V-------------------|------------V--------------------+
|                           Signaling        Signaling          |
|                 IP Agent Gateway(ICON Governance Hub)         |
|                                                               |
|                                                               |
| +-----------------+   +--------------+   +-----------------+  |
| |     ICON        |   | ICON Control |   |ICON Intervention|  |
| |   Observability |   |(Policy&Scope |   |(Halt, Escalate, |  |
| |(Traces,Telemetry|   |  Enforcement)|   |   Rollback)     |  |
| |     Trajectory) |   |              |   |                 |  |
| +-----------------+   +--------------+   +-----------------+  |
+----+------+-----------------+--------------------+------+-----+
     |      |Telemetry        |Dynamic         Stop|      |
     |      | Log             |Policies      /Block|      |
     |      |                 |                    |      |
     |  +---+-----------------+--------------------+--|   |
     |  |                                             |   |
     |  |          IP Network Domain Agent            |   |
     |  |                                             |   |
     |  +--------+---------------------------+--------|   |
     |           |                           |            |
     |           |                           |            |
   +-+-----------+-------+             +-----+------------+-+
   |Ephemeral Task Agent:|             |Ephemeral Task Agent|
   |Quality Optimization |             |  Change Management |
   | (TE Steering)       |             | (Capacity Expand)  |
   +---------------------+             +--------------------+
                 |                           |
        +-------------------------------------------------+
        |                                                 |
        |         NEs: Intelligent Flow Perception        |
        |                                                 |
        +-------------------------------------------------+
~~~~

# Security Considerations

To be discussed in future versions of this document.

--- back

# IANA Considerations

This document has no IANA actions.

# Acknowledgments
{:numbered="false"}

This work has benefited from several discussions at the IETF and the
AI4NETWORK Side Meetings.
