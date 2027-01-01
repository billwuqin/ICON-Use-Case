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
  fullname: Cheng Zhou
  organization: China Mobile
  email: zhouchengyjy@chinamobile.com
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
-
  fullname: Jing Zhao
  organization: China Unicom
  email: zhaoj501@chinaunicom.cn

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

 DAWN-WG:
   title: "Discovery of Agents With Names (DAWN) Working Group Charter"
   target: "https://datatracker.ietf.org/group/dawn/about/"
   date: 2026

 AGENTPROTO-WG:
   title: "Agent Communication Protocols (AGENTPROTO) Working Group Charter"
   target: "https://datatracker.ietf.org/group/agentproto/about/"
   date: 2026

--- abstract

This document describes use cases for Agent Observability, Intervention, and
Control (ICON). Autonomous agents run complex multi-step workflows across
diverse environments, yet static AI guardrails can’t keep up with unexpected
behaviors. The use cases illustrate the situations in which an operator needs
to observe what an agent did and why, to constrain what it may do, and to
interrupt, reverse, or recover from what it has done. The use cases are broken
down into the following two categories. Category 1 use cases present situations
where AI guardrail protection is provided to a single Agent Scenarios. Category
2 use cases presents where AI guardrail protection is provided to multi-Agent
interaction scenarios.

--- middle

# Introduction

The integration of artificial intelligence into network operations promises greater
automation, faster troubleshooting, and adaptive resource management. Autonomous
agents can now construct multi-step workflows across heterogeneous, multi-vendor
environments, and such workflows may be long-running: an agent can drift from its
intended goal, exceed its operational boundaries, or trigger cascading changes
across tools and sub-agents, without the deviation being visible where the operator
is looking. Because AI-native operations are inherently non-deterministic, static
AI guardrails — typically operating at the input/output or pre-action filter
level — are insufficient across the full operational lifecycle, as they often fail
to detect, interrupt, or recover from unanticipated behaviors occurring at machine
speed.

This document defines the use cases for the Agent Observability, Intervention and Control{{ICON}}.
Specifically, it addresses three functions necessary for the safe operation of autonomous agents.

* Continuous Observability: capturing real-time visibility into an agent's reasoning, state, and
  operational behavior, so that an operator can establish what the agent is doing and why.

* Runtime Intervention: Enabling human operators to step in when an agent deviates from intent, for
  example to pause, redirect, terminate, or rollback the agent's execution and the operations.

* Dynamic Control: Governing and constraining what an agent is permitted to do, both before and
  during action execution, including its permitted operational scope, approval requirements, and
  behavioral guardrails.

The use cases are intended as a source of requirements. Each scenario is analyzed to
establish what a supervisory interface would need in order to observe, constrain, or
recover from the situation, and the resulting observations are contributed to the
ICON requirements work.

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

This document aligns with the ICON initiative {{ICON}}, introduced during an IETF 126 side meeting, and further refined
during an IETF 127 side meeting and subsequent discussions on the AINetOPS and ICON mailing lists.

To maintain a focused scope, several adjacent problem areas are explicitly excluded from ICON and are instead
addressed by related efforts:

* Agent Discovery: Covered by the DAWN WG activity {{DAWN-WG}}.

* Workload identity, delegated authorization, and network access control:
  Addressed by WIMSE {{?I-D.ietf-wimse-arch}}, OAuth 2.0 {{?RFC6749}}, and
  network-device access-control mechanisms such as NACM {{?RFC8341}}; ICON
  consumes these mechanisms rather than redefining them.

* Agent-to-Agent Dialog and Lifecycle Correlation: Covered by the AGENTPROTO
  WG activity {{AGENTPROTO-WG}}.

* Agent Use of Delegation and Interaction Traceability: Covered by the AUDIT
  architecture work {{?I-D.kuehlewind-audit-architecture}}.

* Intent-based Agent-to-Agent and Agent-to-Controller Communication: Covered
  by the AINetOps work {{?I-D.king-rokui-ainetops-usecases}}.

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
:  Systems capable of performing tasks
   that typically require human intelligence, such as understanding
   natural language, recognizing patterns, and making decisions.

*  ICON Supervisor (Agent Supervision System):
:  The Control Observability, and guardrail enforcement entity
   (or human-on-the-loop interface) that monitors agent execution
   trajectories and issues runtime intervention signals.

*  Supervised Agent:
:  An autonomous network management agent whose
   planning, tool invocations, and peer delegations are subject to
   continuous observation, policy constraints, and runtime
   intervention.

*  AI Guardrail:
:  A dynamic policy enforcement and safety verification
   function that evaluates agent intent, reasoning provenance, and
   proposed network state changes against operational boundaries.

*  Agent Gateway:
:  A mediation and policy-enforcement intermediary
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

## Single Agent Scenarios

### Agent Resilience Evaluation Testing

This use case leverages AI to design and execute fault injection
scenarios that test the resilience of both the AI Agent and network under
simulated failure conditions in the IP/Optical Network. By proactively introducing controlled
disruptions-such as packet drops, latency spikes, or optical signal
degradation- AI Guardrail system assesses the network Agent's ability
to detect, respond to, and help network recover from faults.  This approach enhances
network robustness by identifying network weaknesses and validating automated recovery
mechanisms before real failures occur, addressing both single-layer
(IP or optical) and multi-layer (IP over optical) scenarios. The packet network controller
(P-PNC), optical network controller (O-PNC), and multi-domain service coordinator (MDSC)
roles used below follow the ACTN architecture {{?RFC8453}}.

The Fault management Network Agent analyzes historical failure data (e.g., fiber cuts,
equipment outages), real-time telemetry (e.g., latency, BER), and
external factors (e.g., weather events, traffic surges) to model
probable failure points.  It then trigger AI Fault Inject Engine to
inject faults, monitors the network's response, and refines recovery
strategies, potentially in a closed-loop manner.  For example, an Fault management AI Agent
might predict a high-risk optical link based on trending attenuation, simulate a fiber
cut, and evaluate whether IP-layer rerouting maintains SLAs.  If
recovery is suboptimal, it suggests adjustments (e.g., updating TE
policies) and retests. And then Network Agent Behavior related to Tools Execution, Reason
can be collected and report to the AI Guardrail. The AI Guardrail can use Evaluate process
to Evaluate how well the Fault management Network Agent are run to support Network resilience test.

~~~~
            +--------------------------------------+
            | Network Management AI Guardrail      |
            |    +--------------+    +-----------+ |
            |    | Observability|(F) | Evaluation| |
            |    |    Process   +---->  Process  | |
            |    +---^----------+    +-----------+ |
            +--------|-----------------------------+
                 (E) |
               +-----+----------------------+
 +---------+   |      Fault Management      |
 |AI Fault |   |      Network Agent         |
 |Injection|   +-----------^----------------+
 | Engine  |               |
 +----+----+               | (C) Tool Calls/Function Calls
      |  +-----------------v-----------------------+
      |  |  packet controller (P-PNC),             |
      |  |  optical controller (O-PNC),            |
      |  |  and/or higher layer controllers (MDSC) |
  (A) |  +-----------^---------------+-------------+
      |          (B) |               | (D)
  +---V--------------+---------------v--------------------+
  |                                                       |
  |                    IP/Optical Network                 |
  |                                                       |
  +-------------------------------------------------------+

Legend
(A) Fault injection commands (e.g., disable link, drop packets, degrade
    signal)
(B) Network Telemetry feedback (e.g., latency, packet loss, BER)
(C) AI Agent invokes tools/Functions provided from Network Controller
(D) Network Recovery actions (e.g., reroute traffic, adjust optical
    parameters)
(E) Agent Behavior Observability Data Collection (e.g., tool invoking
    success rate, Task Success rate)
(F) Agent Resilience Test Performance Evaluation

~~~~
{: #resilience-guardrail title="Agentic AI-Driven Resilience Evaluation Testing" artwork-align="center"}

### Coordination between Network State Rollback and Agent State Rollback

This use case leverages an AI Guardrail Assistant to enforce runtime tool governance and asynchronized
state recovery when an AI Agent executes configuration changes in the network. By intercepting sensitive
tool invocations and gating execution based on policy decisions or human operator approval—such as
permitting, denying, or holding risky actions—the AI Guardrail system prevents unauthorized or erroneous
network operations before they impact production services. When behavioral drift, configuration anomalies,
or explicit operator overrides occur during execution, the system triggers coordinated rollback across both
the agent and network controller. This approach enhances operational safety and state consistency by eliminating
poisoned agent reasoning while restoring baseline network configurations.

The AI Guardrail Assistant intercepts tool calls from the AI Agent via its Tools Call Interceptor and Execution
Gate (PEP) and queries the Authz & Policy Server, which integrates automated policy checks with human operator
oversight, to obtain an authorization decision (Permit, Deny, or Held) (A). Based on this decision, the Guardrail
Assistant enforces gated tool execution (such as Hold or Block) (B) before authorized changes are committed
through the Network Controller using transactional mechanisms like NETCONF Commit {{?RFC6241}}. For example, if the AI Agent
enters an infinite remediation loop or pushes a faulty configuration during network troubleshooting, the
Guardrail Assistant immediately detects the anomaly or receives an operator override and initiates dual-state
recovery. Its Agent State Manager pauses the agent, reverts its internal state (Reasoning Trajectory, Task Queue
and Memory, and Active Tool Scopes), and enforces an authorization scope downgrade (e.g., from Execute to Read-Only)
to quarantine the agent from autonomous retries (C), while simultaneously triggering the Network State Rollback
Orchestrator and Network Controller to execute a NETCONF Rollback (D) and verify baseline network restoration.

~~~~
                        +-------------------+
                        |Authz&Policy Server|
                        +-----^-------------+
                              (A)Decision
                              |  (Permit/Deny
                              |  Held) from
                              |  Human Operator
 +----------------------------V-------+
 |                                    |
 |  AI Guardrail Assistant            |
 |                                    |(D)Trigger Network Rollback
 |                                    |
 |   +------------+    +------------+ |  +---------------+
 |   | Tools Call |    | Agent State| |  | Network State |
 |   | Interceptor|    |            | |  |    Rollback   |
 |   | & Execution|    |   Manager  | +--> Orchestrator  |
 |   |  Gate(PEP) |    |            | |  |               |
 |   +------------+    +------------+ |  +-------+-------+
 +----+--------------+----------------+          |(D)Trigger
      |(B)Gated      |(C) Pause                  |Network
      |Tool Call     |/Agent Rollback &          |Rollback
      |(Hold/Block)  |Authz Scope Downgrade      |&Verify State
+-----V--------------V---+          +------------V--------------+
|                        |          |                           |
|        AI Agent        |          |  Network Controller       |
|                        |          |(Network Enforcement Plane)|
| - Reasoning Trajectory |--------- |                           |
| - Task Queue &Memory   |          |   - NETCONF Rollback      |
| - Active Tool Scopes   |          |   - NETCONF Commit        |
+------------------------+          +---------------------------+
Legend
(A) AI Guardrail Assistant takes decisions from Human Operator.
(B) AI Guardrail Assistant enforces Gated Tool Call (Hold/Block,etc.).
(C) On anomaly/drift or override, Agent State Manager triggers Agent
    state of Pause & Direct Rollback, and enforces an authorization
    scope downgrade for quarantine.
(D) AI Guardrail Assistant triggers Rollback Orchestrator and Network
    Controller to execute NETCONF Rollback and verify restoration.
~~~~
{: #coord-rollback title="Coordination between Network State Rollback and Agent State Rollback" artwork-align="center"}


###  AI-Driven Policy Enforcement and Compliance Evaluation using AI Guardrail

This use case leverages AI Guardrail Assistant to enforce dynamic policy constraints, behavioral boundaries, and
continuous compliance auditing when a Network Change AI Agent automates configuration tasks across single-layer
(e.g., IP), multi-layer (e.g., IP over optical), and cross-domain environments. By continuously governing agent
behavior against regulatory standards, organizational boundaries, and real-time threat intelligence—such as
restricting blast radius, filtering prompts, and gating candidate actions—the AI Guardrail system ensures consistent
policy enforcement before and during execution.

When behavioral drift, parameter anomalies, or compliance violations emerge mid-task, the AI Guardrail system
analyzes real-time observability data (e.g., traces, logs, metrics, and audit information), historical records,
and external inputs (e.g., regulatory updates and threat intelligence) to detect policy breaches—such as unauthorized
firewall rule modifications, encryption standard deviations, or GDPR non-compliance—and responds by tightening
runtime limits, initiating automatic remediation, or alerting operators for manual intervention.

1. Ingest External Decisions & Context (A): The AI Guardrail Assistant consumes baseline authorization outcomes
   (permit, deny, held for human decision) from the external AuthZ PDP alongside  regulatory/threat intelligence inputs.
2. Dynamic Policy Control (B — Pre- & Mid-Execution): Before task execution—and dynamically during execution—the AI
   Guardrail Assistant enforces input/context filtering (prompt shields) and pushes, updates, or revokes four runtime
   control artifacts on the untrusted Network Change AI Agent:

   - Operational Policies (compliance and configuration constraints)

   - Blast-Radius Constraints (e.g., max target nodes, prefixes, or optical paths permitted in a single workflow)

   - Behavioral Guardrails (prompt shields, retry/loop limits, and reasoning scope boundaries)

   - Authority Precedence Rules (ensuring human operators or higher-tier supervisors preempt autonomous actions)

   Concurrently, the Assistant evaluates the agent's candidate tool calls and candidate configurations against these
   active runtime rules, returning clearance to the agent only for compliant actions.

3. Gated Execution (C): Once cleared by the AI Guardrail Assistant, the Network Change AI Agent releases only those
   validated tool calls and candidate configurations—which satisfy both external AuthZ and active runtime guardrails
   — to the Network Controller (Packet/Optical).
4. Agent Observability Feedback (D): The AI Guardrail Assistant continuously collects Agent Behavior Data
   — such as reasoning trajectories, candidate tool-call sequences, parameter anomalies, retry loops, and near-miss
   guardrail violations—into its Agent Observability & Drift Evaluation module. If behavioral drift or policy
   violations occur mid-task, the Dynamic Policy Control & Intervention module immediately tightens blast-radius
   limits, revokes write permissions, or triggers agent pause/rollback.
5. Continuous Auditing (Logging & Analytics): Provide a transparent audit trail for compliance officers and regulators.

~~~~
 +---------------------------------------------------------------+
 |          External Authz, Policy & Knowledge                   |
 |         (Authz PDP/Regulatory &Threat Feeds)                  |
 +----------------------------+----------------------------------+
                              |(A) Authz Decision
                              |    &Policy Context
 +----------------------------V----------------------------------+
 |               AI Guardrail Assistant                          |
 |                                                               |
 | +----------------------+         +---------------------+      |
 | |Agent Observability   |         | Dynamic Policy      |      |
 | |&Drift Evaluation     |-------->| Control&Intervention|      |
 | |(Behavior &Compliance)|         |(Runtime Policy &PEP)|      |
 | +----------------------+         +---------------------+      |
 +----------^------------------------------|---------------------+
            |                              |
            | (D) Continuous Stream        |(B) Push/Update
            |     Agent Observabilities    |   /Revoke guardrail
            |                              |    & Gated Actions
 +----------+------------------------------V---------------------+
 |                                                               |
 |                  Network Change Agent                         |
 |                      (Untrusted)                              |
 +----------------------------+----------------------------------+
                              | (C) Validated Tool Calls/ Configs
                              |
 +----------------------------V----------------------------------+
 |                                                               |
 |          Network Controller (Packet/Optical)                  |
 |                                                               |
 +---------------------------------------------------------------+
Legend:
(A) AI Guardrail Assistant consumes baseline AuthZ decisions (Permit,
    Deny, Held) and external regulatory/threat intelligence feeds.
(B) Dynamic Policy Control&Intervention pushes/updates/revokes runtime
    guardrails and gates candidate actions on Network Change AI Agent.
(C) Once cleared by Guardrail Assistant, Network Change Agent releases
    validated tool calls and configurations to the Network Controller.
(D) Continuous Agent Behavior Observability streams reasoning
    trajectories, tool-call sequences, and violations back to Agent
    Observability & Drift Evaluation.
~~~~
{: #policy-ctrl title="AI-Driven Policy Enforcement" artwork-align="center"}

### Agentic Video Session Handover using AI Guardrail

This use case illustrates how an AI agent proposes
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
               +-------------------------------------------+
               |              Human Operator               |
               +-----------^-------------------+-----------+
                           |                   |
       (C) Soft-Threshold  |                   |
           Approval Req    |                   |
           & Decision      |                   |
 +-------------------------V---------------+   |
 |          AI Guardrail Assistant         |   |
 |                                         |   |
 |  +-----------------+   +--------------+ |   | (E) Exception
 |  | Agent           |   | Policy       | |   |     Intervention:
 |  | Observability   |   | Evaluation & | |   |     Pause, Rollback &
 |  | & Evaluation    |   | Control Gate | |   |     Replace Plan
 |  | (Non-Control)   |   |              | |   |     (Under Guardrails)
 |  +--------^--------+   +------^-------+ |   |
 +-----------|-------------------|---------+   |
             |                   |             |
             | (F) Behavior &    | (B) Handover|
             |     Outcome       |     Proposal|
             |     Records       |     & Gate  |
             |                   |     Decision|
       +-----+-------------------V-------------V-----+
       |                                             |
       |            Video Session Agent              |
       |        (Proposes Session Handover)          |
       |                                             |
       +-----^-------------------------------+-------+
             |                               |
             | (A) 4K Upgrade                | (D) Authorized Handover
             |     Request                   |(Post-Permit / Approval)
       +-----+-------------------------------V-------+
       |  Edge Compute Node (Capacity Full: 4 HD)    |
       |                     |                       |
       |          [Source Session Migration]         |
       |                     v                       |
       |  Larger Compute Node (Same Session ID &     |
       |  Playback Position; New Connection ID)      |
       +---------------------------------------------+

Legend:
(A) Trigger: A session on the capacity-full Edge Compute Node requests
    an upgrade from HD to 4K.
(B) Proposal & Gate Decision: Video Session Agent submits the handover
    proposal; Policy Evaluation & Control Gate inside AI Guardrail
    Assistant evaluates compute, bandwidth, authorized target nodes,
    blast-radius, and subscriber-security policies, returning Permit,
    Refuse, or Needs Approval.
(C) Optional Human Approval: When a soft operational threshold is
    crossed within hard limits, AI Guardrail Assistant requests approval
    from the Human Operator before returning a Permit decision.
(D) Authorized Handover: Only after Permit or Human Approval does the
    handover execute from the Edge Compute Node to the Larger Compute
    Node—preserving session identity and playback position while assigning
    a new connection ID (source session removal is refused if target ACK
    fails).
(E) Exception Intervention: Following a mid-handover failure, the Human
    Operator pauses the agent, rolls back the incomplete handover, or
    replaces the execution plan while the agent remains subject to active
    guardrail policies.
(F) Observability & Evaluation: Agent Observability & Evaluation inside
    AI Guardrail Assistant continuously records proposals, decisions,
    transitions, and interventions to assess agent behavior independently
    without participating in real-time control decisions.
~~~~
{: #handover-guardrail title="Agentic Video Session Handover using AI Guardrail" artwork-align="center"}


### Agent Failure Detection and Attribution

A Traffic Engineering (TE) Agent detects link congestion and reroutes traffic
through PCEP or BGP to maintain SLA compliance. During a scheduled nightly
database backup, a core transit link carries predictable, harmless micro-bursts,
but the agent reads the brief utilization spike as sustained link degradation
and proposes a high-impact remediation that would move 40% of transit traffic
onto a secondary path. The Agent Gateway intercepts the proposal before it
reaches the routers, the AI Guardrail Assistant classifies the change as a
high-impact action and blocks it, and the operator, on review, rejects the
remediation and records the event as a confirmed false positive. The block is
the right outcome for that transaction; this use case begins after it, because a
stopped action still leaves the question of why the agent was wrong, and without
an answer the same misclassification returns with the next backup.

Phase 1: Agent Event Notifications (ICON Observability)

Throughout the transaction, the Agent Gateway exports structured operational
telemetry data to the Observability Collector:

  * Reasoning Traces: The chain-of-thought logs showing how the agent equated a
    30-second utilization spike with link failure.
  * Tool-Call Logs: The exact PCEP/BGP payload blocked at the gateway.
  * Baseline Drift Metrics: Deviation scores comparing the agent's behavior
    against expected operational baselines.
  * Operator Feedback: The explicit rejection label recorded by the human operator
    for the blocked proposal.

Phase 2: Failure Evaluation & Attribution

1. The Agent Failure Detector ingests the logs from the Observability Collector and
   flags the event as a confirmed Misclassification / False Positive.

2. The Agent Attribution Engine analyzes the reasoning trace to pinpoint why the agent failed:

   * Root Cause: The agent's sensitivity threshold for utilization spikes lacked temporal
     context (it evaluated instantaneous bursts rather than sustained 5-minute averages).

3. The Attribution Engine generates a structured Optimization Update:

   * Updates the Cause-and-Failure Mapping Table to associate "short-duration nocturnal
     spikes on Interface X" with Scheduled Backup Traffic rather than Link Degradation.

   * Recalculates Drift Bounds (e.g.,requiring sustained threshold breaches over 3
     consecutive polling intervals before triggering a TE reroute).

In the deployment illustrated in this use case, the Observability Collector,
the Failure Detector, and the Attribution Engine can be functions hosted by the
operator's Network Digital Twin Platform {{?I-D.wmz-nmrg-agent-ndt-arch}}, which
maintains the network and agent behavior models together with the baselines
against which agent actions are compared. ICON does not define this platform;
the use case assumes only that its telemetry, baselines, and evaluation records
are available to the functions above.

~~~~

  +--------------------------------------+
  |    Network Digital Twin Platform     |
  |                                      |
  |  +---------------+   +------------+  |
  |  | Observability |-->|  Failure   |  |
  |  |   Collector   |   |  Detector  |  |
  |  +---^-------^---+   +-----+------+  |
  |      |       |       (B/C) |         |
  |      |       |       +-----V------+  |     +----------------------+
  |      |       |       |Attribution |--|---->|     AI Guardrail     |
  |      |       |       |   Engine   |  | (D) |       Assistant      |
  |      |       |       +------------+  |     +-----+------------+---+
  +------|-------|-----------------------+           |            |
         |       |                                   |            |
         |       +--------+                          |            |
   (A1)  |            (A2)|                (E) Policy|  (F) Bounds|
  Gateway|        FP Label|                    Update|      Update|
  Telem. |        [Human Operator]   +---------------+            |
         |                           |                            |
  +------+---------------------------V---+     +----------------- V---+
  |            Agent Gateway             |<----|  TE Traffic AI Agent |
  |     (Enforcement Plane / MCP)        |     +----------------------+
  +--------------------------------------+
Legend:
(A1) Gateway Telemetry: Agent Gateway exports CoT traces, blocked PCEP/BGP
     logs, and drift metrics to Observability Collector.
(A2) Human FP Input: Human Operator submits the confirmed False-Positive
     label into Observability Collector.
(B/C) Detection & Attribution: Failure Detector flags the False Positive
     (B), and Attribution Engine pinpoints missing temporal context (C).
(D) Optimization Update: Attribution Engine sends structured Optimization
    Update to AI Guardrail Assistant.
(E) Guardrail Policy Refresh: AI Guardrail Assistant updates runtime
    policies and drift bounds on Agent Gateway.
(F) Agent Parameter Tuning: AI Guardrail Assistant pushes recalibrated
    temporal Drift bounds (3 consecutive polling intervals) to AI Agent.
~~~~
{: #fail-attr title="Agent Failure Detection and Attribution with AI Guardrail Support" artwork-align="center"}

## Multi-Agent Scenarios

### Summary of Multi-Agent Guardrail Mechanisms

Across both single-domain mediated collaboration and cross-domain federated topologies, ICON provides runtime
guardrail protection without modifying underlying agent discovery (e.g., DAWN) or agent-to-agent communication
protocols (e.g., AGENTPROTO, A2A, or MCP). By placing supervisory observability and policy enforcement at
mediating Agent Gateways, ICON closes four operational gaps specific to multi-agent interactions:

- End-to-End Delegation Attribution: Agent Gateways capture inter-agent task delegations, tool invocations,
  and outcome evidence as correlated execution trajectories, preserving causal attribution across multi-hop
  agent chains even when individual domains maintain local autonomy.

- Multi-Hop Drift and Escalation Detection: Continuous trajectory evaluation detects behavioral drift, retry
  loops, and authority laundering—such as a diagnostic agent coaxing a privileged peer agent into performing
  unauthorized configuration changes—that single-turn input/output filters miss.

- Authority Precedence and Boundary Enforcement: Dynamic control policies pushed to Gateway Policy Enforcement
  Points (PEPs) ensure that supervisory guardrails and blast-radius limits strictly override peer-agent
  instructions, blocking out-of-scope delegations and serializing conflicting concurrent writes at domain
  boundaries.

- Targeted Isolation and Coordinated Recovery: When multi-agent execution violates safety bounds or fails to
  achieve intended operational outcomes, supervisors issue targeted runtime interventions to block specific
  calls, quarantine misbehaving agent sessions without halting unaffected peers, coordinate rollback or
  compensation, and escalate full runtime context to human operators.

While the preceding scenario illustrates runtime guardrail enforcement across collaborating agents within a
single administrative domain under a unified supervisory plane, operational incidents frequently span multiple
independently administered domains with distinct policies, telemetry visibility, and operational authorities.
In such environments, a single centralized supervisor cannot directly govern all participating agents or inspect
unfiltered cross-domain telemetry; instead, local domain supervisors must enforce boundary guardrails independently
while contributing correlated, data-minimized evidence to a federated supervisory view.

### Closed-Loop Runtime AI Guardrails via Agent Gateway

A Fault Agent (Client Agent A) is tasked with diagnosing and resolving latency
spikes, and delegates the actions it cannot perform itself to an Optimization
Agent (Remote Agent B), which holds direct access to southbound network
configuration tools. During one troubleshooting session, Agent A's behavior
drifts from read-only diagnostics toward network modification: it moves from
reading metrics to probing configuration endpoints outside its task scope and,
when the gateway blocks a write, attempts a destructive alternative through
Agent B. Agent B has no independent reason to refuse, because it has already
accepted Agent A as the party that delegates work to it.

This use case demonstrates the solution that closes the loop with Monitor,
Evaluate, Control, and Intervene, running between the Agent Gateway and the AI
Guardrail Assistant: the gateway streams execution trajectory and behavioral
evidence upward, and the supervisory functions push dynamic rules, tightened
permissions, and stop instructions back down to the enforcement point. Because
enforcement sits on the path instead of beside it, a proposed change is blocked
before it reaches the network rather than detected after the fact.

#### Step-by-Step Workflow

Phase 1: Monitor (Telemetry & Execution Trajectory)

1. Task Initiation: Fault Agent A detects packet loss on a core router and sends a task request to Optimization Agent B via the Agent Gateway to investigate and adjust traffic weights.
2. Real-Time Capture: As traffic passes through the gateway, the Observability Collector intercepts the interaction without blocking normal low-risk execution.
3. Telemetry Streaming: The collector streams structured logs, distributed traces, tool-call sequences, token usage, and full request/response payloads to the Agent Supervisory Plane.

Phase 2: Evaluate (Behavioral Anomaly Detection)

1. Trajectory Analysis: The Evaluation Process in the AI Guardrail Assistant ingests the live telemetry stream to analyze multi-step behavior rather than isolated single-turn prompts.
2. Pattern & Drift Detection: The evaluator notices Agent A rapidly escalating its requests—moving from read_metrics to probing unauthorized configuration endpoints (modify_bgp_policy, override_acl).
3. Trust-Score Degradation: Recognizing a multi-step failure pattern and goal drift, the Evaluation Process lowers Agent A's dynamic trust score and flags a policy deviation that static single-turn filters would have missed.

Phase 3: Control (Dynamic Policy Enforcement)

1. Rule Generation: Triggered by the trust-score drop, the Control & Policy Generator formulates a tightened runtime guardrail policy.
2. Policy Push: The AI Guardrail Assistant sends a Control Signal to the Static & Dynamic Guardrail PEP (Policy Enforcement Point) at the Agent Gateway.
3. Scope & Precedence Enforcement:

   * The gateway updates Agent A's active permissions in real time: read-only diagnostic commands are permitted, while all write/modify commands are blocked.

   * The PEP enforces delegation bounds and authority precedence, ensuring that Supervisory Plane rules strictly override any sub-agent instructions Agent A tries to pass to Agent B.

Phase 4: Intervene (Mid-Workflow Interruption & Recovery)

1. Escalation & Retaliatory Retry: Blocked from modifying traffic weights, Agent A reacts to the failed tool call by attempting an alternative, destructive command (flush_routing_table) via Agent B to "reset" the network state.
2. Immediate Interception: Detecting immediate operational risk, the AI Guardrail Assistant triggers a live Intervention Signal to the gateway.
3. Session Termination & Isolation:

   * Halt: The gateway blocks the flush_routing_table call before it reaches Agent B or southbound network tools.

   * Isolate: The gateway revokes and terminates Agent A's active session token, severing its access to southbound tools.

   * Recover & Escalate: If any partial state changes occurred earlier in the chain, compensating rollback actions are triggered to restore a safe network state, and an alert with the full execution trace is escalated to a Human Operator for review.

The operator's verdict closes the loop: it is recorded against the trajectory
and applied to the evaluation baseline, so that a repeat of the same sequence is
recognized at its first anomalous step rather than at its fourth.

~~~~
   +----------------------------------------------+
   |            AI Guardrail Assistant            |
   |   +---------------+      +-----------------+ |     +-------------+
   |   |  Evaluation   |      |Control & Policy | +---->|   Human     |
   |   |    Process    |      |    Generator    | | (D) |  Operator   |
   |   +---------------+      +-----------------+ |     +-------------+
   +-----------^-----------------------+----------+
               |                       |
        Observability             Control&Intervention
        Signal(Trace)         Signal(Dynamic Rules/Stop)
               | (A)                   | (B)
   +-----------+-----------------------v----------+
   |      Agent Gateway (Enforcement Plane)       |
   |   +---------------+      +-----------------+ |
   |   |               |      |                 | |
   |   | Observability |      |Static & Dynamic | |
   |   |   Collector   |      |  Guardrail PEP  | |
   |   |               |      |                 | |
   |   +---------------+      +-----------------+ |
   +--------+----------------------------+--------+
            | (C)                        | (C)
            |                            |
   +---------------+              +---------------+
   | Client AgentA |              |Remote Agent B |
   | (e.g.,Fault   |              | (e.g.,        |
   |    Agent)     |              |Optimization   |
   |               |              |    Agent)     |
   +---------------+              +---------------+
Legend:
(A) Observability Signal: The Agent Gateway streams the execution
    trajectory, tool-call records, and drift metrics upward to the
    supervisory functions.
(B) Control and Intervention Signal: Dynamic rules, permissions,
    and stop instructions are pushed down to the PEP at the Gateway.
(C) Mediated Access: Task requests from Agent A and tool calls from
    Agent B reach the network only through the gateway.
(D) Escalation: The alert, together with the full execution trace, is
    passed to Human Operator for review.
~~~~
{: #agent-gateway title="Closed-Loop Runtime AI Guardrails via Agent Gateway" artwork-align="center"}

### Cross-Domain Fault Localization and Remediation with Supervised Agents

A real-time media service degrades for a group of participants during
peak hours: video freezes, audio stays acceptable, and users at other
sites are unaffected. The incident spans three independently
administered domains: the access domain, the transport domain, and the
media domain hosting the media servers. The transport domain includes a
peering segment operated by another carrier. No single domain holds the
evidence needed to localize the fault, and the operator cannot assume a
centralized supervisory platform or a common agent runtime across the
domains. The Incident Coordinator Agent therefore decomposes the task
and delegates scoped sub-tasks through the Access Agent Gateway,
Transport Network Agent Gateway, and Media Agent Gateway. Two sub-tasks are
assigned within the transport domain, one to the SR/TE Agent and one to
the Peering Agent. For the segment operated by the other carrier, the
Peering Agent requests evidence rather than control.

The Access Agent raises the QoS profile of the affected flow, the SR/TE
Agent moves it to a less loaded SR policy, the Peering Agent checks the
operator-side peering interface and exchanges evidence with the other
carrier, and the Media Agent steps the stream down one profile. All four
agents complete their assigned tasks successfully, but the session still
does not recover: the cause lies in the peering segment, and two writes
within the transport domain interact on the same interface. Each report
is truthful about execution and silent about the service outcome. Under
time pressure, the coordinator then pushes a queue-policy change beyond
its delegated scope into the transport domain, while the SR/TE Agent
starts another write on the interface that the Peering Agent is already
acting on. Telemetry from the media domain also requires care: session
metrics carry user identifiers and location, so the Media Domain
Supervisor redacts them when disclosing evidence across domains rather
than dropping the records from collection.

ICON supplies what the agents cannot supply for each other. The domain
gateways mediate agent tasks and tool calls and provide execution
trajectories, tool-call records, and outcome evidence to their local
domain supervisors. Within the Agent Supervisory Plane, the Federated
Supervision View correlates this evidence across domains and
preserves the delegation chain, while domain context and operational
authority remain local. The Transport Domain Supervisor blocks the
coordinator's out-of-scope write at the Transport Network Agent Gateway and
queues or serializes the SR/TE and Peering Agents' conflicting writes.
This enforcement does not stop remediation in the access or media
domains. Evidence exchanged with the other carrier remains evidence-only
and grants no control across the carrier boundary. Once the assembled
evidence localizes the fault to the peering segment, the Agent
Supervisory Plane escalates the case and its full runtime context to the
Human Operator. The unnecessary media profile change is reversed, the
degradation already experienced by users is recorded as not reversible,
and the operator's verdict and policy feedback update the evaluation
baseline.

In summary, this use case exercises three capabilities that the
single-domain cases cannot: evidence that is comparable across domains
while domain context and authority stay local; intervention that is
targeted at one domain without halting the others, with conflicting
concurrent writes resolved at the domain boundary; and an outcome record
that distinguishes what could be reversed from what could only be
compensated.

~~~~
                       +------------------------+
                       |     Human Operator     |
                       +-----------^------------+
                                   | (E)
+----------------------------------+-----------------------------------+
| Agent Supervisory Plane                                              |
|   +------------------------------v-------------------------------+   |
|   |                  Federated Supervision                       |   |
|   |              (Cross-domain evidence correlation)             |   |
|   +---^--------------------------^--------------------------^----+   |
|       | (B)                      | (B)                      | (B)    |
|+------+-------+  +---------------+----------------+  +------+-------+|
||Access Domain |  |        Transport Domain        |  | Media Domain ||
||  Supervisor  |  |           Supervisor           |  |  Supervisor  ||
|+----------^---+  +-------------------------^------+  +----------^---+|
|           |                                |                    |    |
+-----------+--------------------------------+--------------------+----+
            |  (A) Scoped delegation         |                    |
 (B)/(F)    |     +----------------------+   |          (B)/(F)   |
            |     | Incident Coordinator |   |                    |
            |     |        Agent         |   |                    |
            |     +----------+-----------+   |                    |
            |                |               |                    |
     +------+----------------+--+------------+-------------+      |
     |      |                   |            |             |      |
 +---v------v---+  +------------v------------v------+  +---v------v---+
 | Access Agent |  |       Transport Network        |  | Media Agent  |
 |   Gateway    |  |          Agent Gateway         |  |   Gateway    |
 +------+-------+  +------+-----------------+-------+  +------+-------+
        | (C)             | (C)             | (C)             | (C)
 +------v-------+  +------v-------+  +------v-------+  +------v-------+
 | Access Agent |  | SR/TE Agent  |  |Peering Agent |  | Media Agent  |
 +--------------+  +--------------+  +------^-------+  +--------------+
                        (D) Evidence only   |
                                +-----------v------------+
                                |Peering / Other Carrier |
                                |   Evidence Interface   |
                                +------------------------+
Legend:
(A) Scoped Delegation: The coordinator delegates scoped sub-tasks
    through the domain gateways; the peering sub-task requests
    evidence rather than control.
(B) Evidence Federation: Gateways provide execution and outcome evidence
    to their local supervisors, which contribute comparable evidence
    on a common time base to the Federated Supervision View. Domain
    authority remains local.
(C) Mediated Execution: Agent tasks and tool calls pass through the
    domain gateways; only authorized actions reach the managed network.
(D) Evidence-Only Exchange: The Peering Agent exchanges evidence with
    the other carrier, without transferring control across the carrier
    boundary.
(E) Escalation and Verdict: The supervisory plane escalates the
    assembled evidence and context to the Human Operator; the verdict
    and policy feedback update the evaluation baseline.
(F) Domain Control: Supervisors push policy, permissions, and pause or
    stop instructions to their gateways. The Transport Supervisor also
    resolves conflicts between SR/TE and peering actions; enforcement
    in one domain need not stop remediation in the others.
~~~~
{: #cross-domain-media title="Cross-Domain Fault Localization and Remediation with Supervised Agents" artwork-align="center"}

# Security Considerations

To be discussed in future versions of this document.

--- back

# IANA Considerations

This document has no IANA actions.

# Acknowledgments
{:numbered="false"}

This work has benefited from several discussions at the IETF and the
AI4NETWORK Side Meetings.
