---
title: "A YANG Data Model for Network Diagnosis using Scheduled Sequences of OAM Tests"
abbrev: "Scheduling OAM YANG"
category: std

docname: draft-ietf-opsawg-scheduling-oam-tests-latest
submissiontype: IETF  # also: "independent", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Operations and Management Area Working Group"
keyword:
 - OAM
 - Scheduling
 - Unitary Test
 - Sequence Test
venue:
  group: "Operations and Management Area Working Group"
  type: "Working Group"
  mail: "opsawg@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/opsawg/"
  github: "vlopezalvarez/draft-contreras-opsawg-scheduling-oam-tests"
  latest: "https://vlopezalvarez.github.io/draft-contreras-opsawg-scheduling-oam-tests/draft-ietf-opsawg-scheduling-oam-tests.html"

author:
 -
    fullname: Luis M. Contreras
    organization: Telefonica
    email: "luismiguel.contrerasmurillo@telefonica.com"
 -
    fullname: Victor Lopez
    organization: Nokia
    email: "victor.lopez@nokia.com"
 -
   fullname: Qin Wu
   organization: Huawei
   email: "bill.wu@huawei.com"

normative:

informative:

   ITU-T-Y1731:
              title: "OAM Functions and Mechanisms for Ethernet-based
                 Networks"
              date: 2023-06-13
              target: https://www.itu.int/rec/T-REC-Y.1731/en
   ITU-T-G81131:
             title: "Operation and maintenance mechanism for T-MPLS layer networks"
             date: 2007-04
             target: https://www.itu.int/rec/T-REC-G.8113.1-201611-I!Cor1
   IEEE-8021Q:
            title: "IEEE Standard for Local and metropolitan area networks - Media Access Control (MAC) Bridges and Virtual Bridged Local Area Networks"
            date: 2012-10
            target: https://standards.ieee.org/ieee/802.1Q/6844/
   IEEE-8021ag:
           title: "IEEE Standard for Local and Metropolitan Area Networks – Bridges and Bridged Networks – Connectivity Fault Management"
           date: 2007
           target: https://standards.ieee.org/ieee/802.1ag/3597/

--- abstract

This document defines a YANG Data Model to support scheduled network diagnosis using Operations,
Administration, and Maintenance (OAM) tests. The data model comprises two YANG modules ("oam-unitary-test" and
"oam-sequence-test") used to manage the lifecycle of network diagnosis procedures, intended
for use by external management and orchestration systems (including SDN controllers and network
orchestrators), rather than by individual network nodes.

--- middle

# Introduction

Operations, Administration, and Maintenance (OAM) tasks are fundamental functions of the network
management (see, e.g., {{?RFC7276}}). Given the emergence of data models and their utilization in
Service Provider's network management and the need to automate the overall service management
lifecycle {{?RFC8969}}, managing OAM operations is also essential. Relevant data models are still
missing to cover specific needs.

The term OAM is used in this document as defined in {{?RFC6291}} and further characterized according
to the classification guidelines in {{!RFC10014}}. The scope of this document applies primarily to
active and hybrid OAM mechanisms, as scheduling tests generally implies the generation of additional
OAM traffic. Passive OAM mechanisms are not the focus of this work.

Specifically, OAM functions provide the means to identify and isolate faults, measure and report the
network performance (see {{Section 4.2 of ?RFC6632}}). For example, {{!RFC5860}} defines the three main
areas involved in OAM:

* Fault management, which allows network operators quickly identify and isolate faults in the network.
   Examples of these mechanisms for fault detection and isolation are: continuity check, link trace,
   and loopback.

* Performance management enables monitoring network performance and diagnosing performance issues
   (i.e., degradation). Some of the measurements such as packet delay measurement, packet delay
   variation measurement, and packet loss measurement.

* Security management defines mechanisms to protect OAM communications from unauthorized access
   and tampering.

{{?RFC7276}} presents OAM tools for detecting and isolating failures in networks and for performance
monitoring. Some examples of such tools are:

* Continuity Check: This function verifies that a path exists between two points in a network and
   that the path is operational. Some technologies following this approach are Y.1731 Continuity
   Check {{ITU-T-Y1731}}, Ethernet OAM Continuity Check {{IEEE-8021Q}}, MPLS-TP BFD CC {{?RFC6428}}.

* Loopback: This function allows a device to loop back a received packet back to the sender for
   diagnostic purposes. There are multiple technologies for this function, like IP Ping {{?RFC0792}},
   {{?RFC4443}}, VCCV Ping {{?RFC5085}}, LSP Ping {{?RFC4379}}, or Ethernet Loopback {{IEEE-8021Q}}.

* Link Trace: This function allows a network operator to trace a path through a network from one
   endpoint to another. Some technologies following this approach are Y.1731 Linktrace {{ITU-T-Y1731}}
   or IP traceroute {{?RFC0792}} {{?RFC4443}}.

* Performance Monitoring: This function allows a network operator to monitor the performance of a
   network and to identify and diagnose performance issues. Protocols like TWAMP {{?RFC5357}}, STAMP
   {{?RFC8762}}, Alternative Marking {{?RFC9341}}, IOAM (In Situ OAM) {{?RFC9197}}, or Y.1731 DMM/SLM
   {{ITU-T-Y1731}} can obtain performance measurements.

Incident Management {{?I-D.ietf-nmop-network-incident-yang}} focuses on
the network incident diagnosis, which can be favored by dynamic invocation of OAM tests.

{{?RFC8531}}, {{?RFC8532}}, and {{?RFC8533}} define YANG data models for OAM technologies:

o {{?RFC8531}} "A YANG Data Model for Connection Oriented OAM": defines
   a YANG data model for connection-oriented OAM protocols.  The main
   aim of this document is to define a generic YANG data model that can
   be used to configure, control, and monitor connection-oriented OAM
   protocols such as MPLS-TP OAM {{?RFC6371}} and TRILL OAM {{?RFC7174}}.

o {{?RFC8532}} "A YANG Data Model for Connectionless OAM Protocols": provides
   a generic YANG data model that can be used to configure, control, and monitor
   connectionless OAM protocols such as BFD (Bidirectional Forwarding Detection)
   {{?RFC5880}}, ICMP Ping {{?RFC792}} {{?RFC4443}}, and LSP Ping {{?RFC8029}}.

o {{?RFC8533}} "A YANG Data Model for Retrieval Methods for the Management of OAM
   Protocols that Use Connectionless Communications": provides a YANG data model
   that can be used to retrieve information related to OAM protocols such as BFD
   (Bidirectional Forwarding Detection) {{?RFC5880}}, ICMP Ping {{?RFC792}}
   {{?RFC4443}}, and LSP Ping {{?RFC8029}}.

These OAM related YANG data models at the device level defined parameters required for each of the
different tests that are used in network elements. This work aims to reuse and build upon
existing YANG data models for OAM technologies, such as those defined in {{?RFC8531}}, {{?RFC8532}},
and {{?RFC8533}}. By leveraging these foundational models, this document specifies two Network
Models {{!RFC8969}} for scheduling and coordinating sequences of OAM tests, enabling more advanced
and automated network diagnosis procedures. In addition to reusing the device-level OAM YANG data models
from {{?RFC8531}}, {{?RFC8532}}, and {{?RFC8533}}, this document builds upon the generic scheduling
framework defined in {{!RFC9922}}. The `ietf-schedule` module provides reusable groupings and
mechanisms for specifying periods of time, recurrence rules, and scheduling status. These constructs
are directly imported and used in the OAM unitary test and OAM sequence test models defined in this
document, enabling precise scheduling, repetition, and conflict reporting for OAM tasks in a
network-wide context.

## Terminology and Notations

This document assumes that the reader is familiar with the contents of {{!RFC7950}} "The YANG 1.1
Data Modeling Language".

Following terms are used for the representation of this data model:

o OAM Unitary Test: A single scheduled OAM diagnostic procedure. At each scheduled
  occurrence, every network element listed in the `ne-config` list is configured
  and executed as part of that one procedure under one schedule and one
  `unitary-test-status` state machine. When the procedure spans multiple network
  elements, each `ne-config` entry MUST use the same `test-type` identity (for
  example, TWAMP on each node), while the mounted configuration under `root` MAY
  differ per node (for example, TWAMP session-sender on one node and
  session-reflector on another). Multiple measurement sessions on the same node
  (for example, two entries in a mounted TWAMP `test-session` list) are device-model
  configuration for that node, not separate unitary tests.

o OAM sequence test: An ordered collection of OAM unitary test steps that share one
  schedule on the sequence. At each scheduled occurrence, the steps are usually executed in
  user-specified order (`ordered-by user`). Each step reuses the unitary-test
  template (including its own `ne-config` list) and MAY use a different `test-type`
  from other steps, on the same or on different network elements. Use a sequence
  when diagnosis requires multiple distinct OAM procedures in a defined order (for
  example, a connectivity check followed by TWAMP, or tests using different OAM
  technologies).

Tree diagrams used in this document follow the notation defined in {{!RFC8340}}.

This document adopts the OAM characterization defined in {{!RFC10014}}, in particular:

o Active OAM: uses dedicated OAM packets to assess network performance or verify continuity.

o Passive OAM: observes existing data traffic without injecting OAM packets.

o Hybrid OAM: combines active and passive methods.

The use of the terms in-band and out-of-band is avoided in this document, consistent with {{!RFC10014}}.

## Requirements Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED",
"NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in  {{!RFC2119}},
{{!RFC8174}} when, and only when, they appear in all capitals, as shown here.

## Prefix in Data Node Names

In this document, names of data nodes and other data model objects will be prefixed using the standard prefix
associated with the corresponding YANG imported modules, as shown in the following table.

| Prefix | Yang Module            | Reference    |
| ------ | ---------------------- | ------------ |
| oamut  | ietf-oam-unitary-test  | RFCXXXX      |
| oamts  | ietf-oam-sequence-test | RFCXXXX      |
| yang   | ietf-yang-types        | {{!RFC6991}} |
{: #tab-prefixes title="Prefixes and Corresponding YANG Modules"}

> RFC Editor Note:
> Please replace XXXX with the RFC number assigned to this document if the document becomes a RFC. Please
> remove this note in that case.

# Sample OAM Test Scheduling Network Model Usage

A service provider network's management operations can be automated
using a variety of means such as interfaces based on YANG modules
{{!RFC8969}} {{!RFC6241}} {{!RFC8040}}.  From that standpoint, and considering
the architecture depicted in {{scheduling-model-usage}}, The goal of this document is to
provide a mechanism to via a YANG-based northbound interface using ietf-oam-unitary-test
and ietf-oam-sequence-test, manage the lifecycle of network diagnosis procedure from
the network controller to network elements with a focus on scheduling Network Diagnosis.
In addition, both the service orchestrator and the network controller can use schema mount
mechanism {{!RFC8528}} to retrieve ietf-yang-library data from the underlying network element
and instantiate specific device-level OAM modules the network element supports under the
designated data node (labeled as a mount-point) through YANG based interface or device CLI,
a local script. If multiple identical devices are being managed, the network controller can
reference a shared schema entry configured in its own/schema-mounts state data to mount
the same model structure across all those network element locations. For more details on
how schema mount works please refer to {{!RFC8528}}.

~~~~
                               +-----------------+
                               |     Customer    |
                               +--------+--------+
               Customer Service Models  |
                  (e.g., L3SM, L2SM)    |
                               +--------+--------+
                               |    Service      |
                               |  Orchestration  |
                               +------+---+------+
                   Network Models     |   | OAM Test Scheduling
                 (e.g., L3NM, L2NM)   |   | Network Model
                                      |   | e.g.,ietf-oam-unitary-test
                               +------+---+------+
                               |     Network     |
                               |   Controller    |
                               +--------+--------+
                                        | Device OAM Model
                                        | (e.g., BFD, Connection
                                        | -oriented OAM)
                  +---------------------+---------------------+
                  |                  Network                  |
                  +-------------------------------------------+

~~~~
{: #scheduling-model-usage title="OAM Test Scheduling Network Model Usage" artwork-align="center"}

# Network-wide OAM Use Cases

This document covers how to use OAM for network-wide use cases. These use cases rely primarily
on active or hybrid OAM methods, depending on whether dedicated test packets or augmented data
packets are used, following {{!RFC10014}}.

The following illustrative examples are provided.

## Troubleshooting

After the detection of a problem {{?RFC9940}} in the network, OAM tests are performed to find the root
cause for the detected problem. However, a detected problem can be caused by a variety of factors, such
as a misconfiguration, hardware failure, or a software bug. OAM tests can help identify likely root
causes by testing specific components of the network and looking for anomalies or issues. Also, the
reliability and efficiency of the tests depend on the nature of the test itself.

There are a variety of OAM tests that can be executed as a function of the target scenario. For example,
if the issue is related to a Layer 2 capability, specific tests can be designed and run to check the status
of the path via Ethernet Linktrace and later run an Ethernet Loopback to a concrete network element. These tests
can be coupled with others to test if any filtering is in place by varying, e.g., some Layer 2 fields or
checking the configuration of relevant nodes.  If these tests are correct, the operator may want to check
the availability of the service (or its delivered performance).

Even though the troubleshooting process may be different depending on the problem detected, there are certain
common procedures or logics that can be executed in order to narrow down the cause of the problem and thus help
locate candidate root cause.

## Birth Certificate

The aim of a birth certificate process is to validate that all relevant parameters are set appropriately in
accordance with the target network service. The birth certificate process is done once the configuration of
the network elements is completed, and they are ready for service.

If the birth certificate is successful, it means that the network service is functioning correctly (that is,
measured service is matching the expected service) and meets the requirements defined by the operator. The
process requires running a set of OAM tasks (e.g., tests) to verify that the service is performing as expected.

The set of OAM tests conducted as part of a birth certificate process depends on the network service that is
tested.  For example, if the service is a Virtual Private Network (VPN), Two-Way Active Measurement Protocol
(TWAMP) Light {{!RFC5357}} will be used, while if the service is an E-LINE, ITU-T Y.1731 Ethernet PM
tests {{ITU-T-Y1731}} will be executed.

Typically, once the birth certificate process has been completed and the OAM tests have been executed, the test
results are stored as part of the documentation process performed by the operator. Many of these tasks take place
during pre-deployment phases.

## Proactive Supervision

Some network services require fulfillment of strict Service Level Agreements (SLAs).  An SLA defines the
performance parameters that the service must fulfill in order to meet the requirements of the customer or end
user (e.g., IP Connectivity Provisioning Profile (CPP) {{?RFC7297}} and Network Slice Service {{?RFC9543}}).

As part of service fulfillment and assurance (e.g., Section 2.3.3 of {{?RFC4176}}), proactive verification is
undertaken to assess whether SLAs are met and implement appropriate adjustment measures when service distortion
is observed. Proactive supervision requires running tests not only end-to-end, but also on service components to
identify early symptoms and resolve issues before they impact the customer or end user. This help prevent or
minimize the impact of the end user. Mitigation action may be enforced to alleviate the impact of networks incidents
and nullify the impact on services that are delivered via that network.

Proactive testing might be done via OAM tests. These tests can be run periodically at regular intervals depending
on the specific SLA requirements and the network operator procedures. These procedures may require documenting the
test results for future auditing processes with the customers (eventually, negotiated and agreed with a customer
as part of service assurance).

## Performance-based Traffic Engineering and Routing

Path Computation Elements (PCEs) are used to compute end-to-end paths in a network {{?RFC4655}}. PCEs are used for
Traffic Engineering (TE) purposes (e.g., optimize network performance, reduce congestion, and improve the overall
user experience).

There are different algorithms to calculate a path in the network for some of them the PCE requires traffic
engineering information. TE information includes data such as link metrics, bandwidth availability, and routing
constraints. By using this information, the PCE can compute the optimal path for a particular service {{!RFC8233}},
taking into account its constraints and requirements. In addition to TE Metric Extensions in OSPF {{!RFC7471}}
or IS-IS {{!RFC7810}}, OAM techniques also allow obtaining link metrics like delay and loss which can be used in
the PCE algorithms.

# Modelling the Scheduling of OAM Tests

This document specifies two models: OAM Unitary Test and OAM sequence test models.

### Relationship Between OAM Unitary Test and OAM Sequence Test

An OAM unitary test models one logical diagnosis action at one point in time (or on
each recurrence of that schedule). All `ne-config` entries under the same
`oam-unitary-test` list instance cooperate toward that action—for example, configuring
the TWAMP sender and reflector for one measurement campaign. The orchestrator still
applies one schedule and tracks one `unitary-test-status` for the whole instance.

An OAM sequence test chains several such actions. Each `unitary-test` list entry under
`oam-sequence-test` is a step with its own `ne-config` list and MAY select a different
`test-type` than other steps. The sequence shares the schedule on the parent
`sequence-test` and advances through steps in list order; `sequence-test-status`
reflects progress across the chain. If two procedures do not need ordering or the same
scheduling, they SHOULD be modeled as separate unitary tests rather than as steps in a
sequence.

## OAM Unitary Test {#oam-ut}

The OAM unitary test model encompasses parameters that define a specific type of OAM test to be performed. The
YANG model includes a container named "oam-unitary-tests" that serves as a container for activating OAM unitary
tests for network diagnosis procedures. Within the container, there is a list called "oam-unitary-test" representing
a list of specific OAM unitary tests. The list key is defined as "name", which provides a unique name for each test.
Each OAM test in the list contains a "ne-config" list with "ne-id" as list key and
references a test type with its concrete parameters. The test type indicates which OAM
test YANG module is mounted at the "root" mount point for that "ne-config" list entry.
All `ne-config` entries under the same `oam-unitary-test` MUST share the same
`test-type`; per-node differences are expressed only in the mounted data under `root`
(see {{ex-create-twp-oam}}).

In addition, each OAM unitary test has two temporal parameters: "period" container and "recurrence" container.
Both import groupings from the "ietf-schedule" module from {{!RFC9922}}. "period" container identifies the one shot period
values that contain a precise period of time and can be used to support on-demand troubleshooting, while "recurrence" container
identifies the properties that contain a recurrence rule specification and can be used to periodic troubleshooting. To
support on-demand troubleshooting and periodical troubleshooting, this document relies on standard data store configuration
writes (like NETCONF edit-config or RESTCONF POST/PUT) rather than creating a custom RPC, while reading state via NETCONF get
operations {{!RFC6241}} or subscription to YANG notifications to dynamically stream the unitary-test-status {{!RFC8639}},
{{!RFC8641}}. Moreover, "schedule:schedule-status" grouping has been imported from {{!RFC9922}} to describe common properties
of scheduling status. Wrap-around of the "counter" and "failure-counter" leaves is as specified in {{!RFC9922}}.
"unitary-test-status" leaf indicates the state of the OAM unitary test (see the state machine in {{st-unitary-test-status}}).

Each oam-unitary-test instance defined by this model is conceptually an instance of an active or hybrid OAM
operation, since it triggers the generation or coordination of OAM packets. The YANG model allows such differentiation
by referencing the underlying test type identity.

{{oam-uni-test-tree-st}} shows the structure of OAM Unitary Test module:

~~~~
module: ietf-oam-unitary-test
  +--rw oam-unitary-tests
     +--rw oam-unitary-test* [name]
        +--rw name                      string
        +--rw ne-config* [ne-id]
        |  +--rw ne-id        union
        |  +--rw managed?     boolean
        |  +--rw test-type?   identityref
        |  +--rw root
        +--rw state?                    identityref
        +--rw version?                  uint16
        +--rw schedule-type?            identityref
        +--ro local-time?               yang:date-and-time
        +--ro last-update?              yang:date-and-time
        +--ro counter?                  yang:counter32
        +--ro last-occurrence?          yang:date-and-time
        +--ro upcoming-occurrence?      yang:date-and-time
        +--ro last-failed-occurrence?   yang:date-and-time
        +--ro failure-counter?          yang:counter32
        +--ro unitary-test-status?      identityref
        +--rw (schedule-class)?
           +--:(period)
           |  +--rw period
           |     +--rw period-description?     string
           |     +--rw period-start?           yang:date-and-time
           |     +--rw time-zone-identifier?   sys:timezone-name
           |     +--rw (period-type)?
           |        +--:(explicit)
           |        |  +--rw period-end?       yang:date-and-time
           |        +--:(duration)
           |           +--rw duration?         duration
           +--:(recurrence)
              +--rw recurrence
                 +--rw recurrence-first
                 |  +--rw start-time-utc?   yang:date-and-time
                 |  +--rw duration?         uint32
                 +--rw (recurrence-end)?
                 |  +--:(until)
                 |  |  +--rw utc-until?          yang:date-and-time
                 |  +--:(count)
                 |     +--rw count?              uint32
                 +--rw recurrence-description?   string
                 +--rw frequency?                identityref
                 +--rw interval?                 uint32
~~~~
{: #oam-uni-test-tree-st title="Tree Structure of OAM Unitary Test" artwork-align="center"}

### Unitary Test Status State Machine
The 'unitary-test-status' state machine is shown in {{st-unitary-test-status}}. The state machine includes the following
states:

* "planned": The initial state where the test is planned by the management and hasn't been applied to any network element.
* "configured": The state where the test is being configured. This state is triggered when the planned test configuration
                is applied to one or more network element(s).
* "ready": The state where the test is ready to be executed. This state is triggered after the planned test configuration
           is applied and before the test is executed.
* "on-going": The state where the test is currently running. This state is triggered when the test has been executed but
               the test results haven't been produced.
* "error": The state where an error occurs during the test. This state is triggered when the test has not been conducted
           successfully. Implementations may report a more specific error cause using child identities such as
           "resource-contention" or "priority-conflict".
* "stop": The state where the test is manually stopped. This state is triggered when the test is manually interrupted,
          using mechanisms which are outside the scope of this document. A manual stop is not a successful completion and
          is not an execution error; the next cycle,   if any, starts from "planned".
* "success": The final state where the test is completed. This state is triggered when the test has been conducted successfully.

Note that how state transition triggering generation of YANG notifications and how external management and orchestration
systems subscribe to these YANG notifications are not in the scope of this document.

~~~~

   +---------+      +----------+      +---------+
+->| planned |----->|configured|----->|  ready  |
|  +---------+      +----------+      +---------+
|    A   A   A              |              |
|    |   |   |              |              V
|    |   |   |  +-------+   |          +----------+
|    |   |   ---| error |<--+----------| on-going |
|    |   |      +-------+              +----------+
|    |   |                                 |
|    |   |          +--------+             |
|    |   +----------|  stop  |<------------+
|    |              +--------+             |
|    |                                     |
| +---------+                              |
+-| success |<-----------------------------+
  +---------+

~~~~
{: #st-unitary-test-status title="OAM Unitary Test State Machine" artwork-align="center"}

## OAM Sequence Test {#oam-ts}

The OAM sequence test model consists of a collection of OAM unitary test steps that are executed based on
specified time constraints, repetitions, ordering, and reporting outputs. These sequences provide a
structured approach to running multiple OAM procedures in a coordinated manner, including cases where
successive steps use different `test-type` values or target different network elements. Note that each test sequence
is local sequence configuration; any later changes to the configured unitary test template in the
ietf-oam-unitary-test should not silently change an already configured sequence.

Each OAM unitary test in Each OAM test sequence references an OAM unitary test type with its concrete
parameters to indicate which OAM Test YANG module, is mounted at the "root" mount point for that "ne-config"
list entry. Each OAM test sequence has two temporal parameters related to time constraints: "period"
container and "recurrence" container and one constraint related to ordering: "ordered-by user". Time
constraints parameters are imported from the "ietf-schedule" module from {{!RFC9922}}. "period" identifies
the one shot period values that contain a precise period of time and can be used to support on demand
troubleshooting, while "recurrence" identifies the properties that contain a recurrence rule specification
and can be used to support periodical troubleshooting. Note that the "recurrence" is only intended to expose
current and latest summary state, per occurrence result history is outside the scope of this document.
Future extension can choose to define notifications or other result model to report per occurence result history.

To support on-demand troubleshooting and periodical
troubleshooting, this document relies on standard data store configuration writes (like NETCONF edit-config
or RESTCONF POST/PUT) rather than creating a custom RPC, while reading state via NETCONF get operations
{{!RFC6241}} or subscription to YANG notifications to dynamically stream the sequence-test-status
{{!RFC8639}}, {{RFC8641}}. Moreover, "ordered-by user" YANG statement indicates that the user is responsible
for the ordering on a collection of OAM unitary tests. "sequence-test-status" shows the state of the OAM test
sequence. "state" imported from the "ietf-schedule" module indicates the current state of the schedule.

Note that repetition is specified by "count" parameter and only applies to the recurrence
schedule type. If no count is indicated, the test is considered to run indefinitely. In case of the
recurrence schedule type, both frequency and interval should be specified. Each execution runs at the
scheduled recurrence interval. Since the OAM sequence test model consists of a collection of OAM unitary
tests, one or more tests on one or multiple ne nodes in the sequence might get an error, however error
in one or more tests doesn't prevent the subsequent tests or remaining tests on the same ne nodes or on
various different ne nodes to execute. In addition, any change to the ordering of the OAM sequence test
will lead to different reporting output results therefore the user should have full control on the
ordering and "ordered-by user" YANG statement needs to be specified. "ordered-by user" YANG statement
indicates that the user is responsible for the ordering on a collection of OAM unitary tests. If two or
more tests are to run concurrently, they MUST be run in the order specified by the user.

{{oam-sequence-test-tree-st}} shows the structure of OAM sequence test module:

~~~~
module: ietf-oam-sequence-test
  +--rw oam-sequence-test
     +--rw sequence-test* [name]
        +--rw name                      string
        +--rw unitary-test* [name]
        |  +--rw name         string
        |  +--rw ne-config* [ne-id]
        |     +--rw ne-id        union
        |     +--rw managed?     boolean
        |     +--rw test-type?   identityref
        |     +--rw root
        +--rw state?                    identityref
        +--rw version?                  uint16
        +--rw schedule-type?            identityref
        +--ro local-time?               yang:date-and-time
        +--ro last-update?              yang:date-and-time
        +--ro counter?                  yang:counter32
        +--ro last-occurrence?          yang:date-and-time
        +--ro upcoming-occurrence?      yang:date-and-time
        +--ro last-failed-occurrence?   yang:date-and-time
        +--ro failure-counter?          yang:counter32
        +--ro sequence-test-status?     identityref
        +--rw (schedule-class)?
           +--:(period)
           |  +--rw period
           |     +--rw period-description?     string
           |     +--rw period-start?           yang:date-and-time
           |     +--rw time-zone-identifier?   sys:timezone-name
           |     +--rw (period-type)?
           |        +--:(explicit)
           |        |  +--rw period-end?       yang:date-and-time
           |        +--:(duration)
           |           +--rw duration?         duration
           +--:(recurrence)
              +--rw recurrence
                 +--rw recurrence-first
                 |  +--rw start-time-utc?   yang:date-and-time
                 |  +--rw duration?         uint32
                 +--rw (recurrence-end)?
                 |  +--:(until)
                 |  |  +--rw utc-until?          yang:date-and-time
                 |  +--:(count)
                 |     +--rw count?              uint32
                 +--rw recurrence-description?   string
                 +--rw frequency?                identityref
                 +--rw interval?                 uint32
~~~~
{: #oam-sequence-test-tree-st title="OAM sequence test" artwork-align="center"}

### Sequence Test Status State Machine

The 'sequence-test-status' state machine is shown in {{st-sequence-test-status}}. The state machine
includes the following states:

* "planned": The initial state where the sequence test is planned by the management and hasn't been applied to
             any network element.
* "configured": The state where the sequence test is being configured. This state is triggered when the planned
                test configuration is applied to one or more network element.
* "ready": The state where the sequence test is ready to be executed. This state is triggered after the planned
           test configuration is applied and before the test is executed.
* "on-going": The state where the sequence test is currently running. This state is triggered when the test has
              been executed but the test results haven't been produced.
* "error": The state where an error occurs during the sequence test. This state is triggered when one or more tests
           haven't been conducted successfully. Implementations may report a more specific error cause using
           child identities such as "resource-contention" or "priority-conflict".
* "stop": The state where the sequence test is manually stopped. This state is triggered when the test is manually
          interrupted,, using mechanisms which are outside the scope of this document. A manual stop is not a
          sequence failure and is not a successful completion; the next cycle, if any, starts from "planned".
* "failure": The state when error occurs for one or more unitary tests in the sequence test while the sequence test continues to
             execute remaining unitary tests.
* "success": The final state where all Unitary Tests in the sequence test are completed. This state is triggered when all unitary tests
             in the sequence test have been conducted successfully.

Note that how state transition triggering generation of YANG notifications and how external management and
orchestration systems subscribe to these YANG notifications are not in the scope of this document.

~~~~

    +---------+      +----------+      +---------+
 +->| planned |----->|configured|----->|  ready  |
 |  +---------+      +----------+      +---------+
 |    A   A   A             |              |
 |    |   |   |             |              V
 |    |   |   | +-------+   |          +----------+
 |    |   |   +-| error |<--+----------| on-going |
 |    |   |     +-------+              +----------+
 |    |   |                                |
 |    |   |         +--------+             |
 |    |   +---------|  stop  |<------------+
 |    |             +--------+             |
 |    |                                    |
 |    |         +---------+                |
 |    +---------| failure |<---------------+
 |              +---------+                |
 |                                         |
 | +---------+                             |
 +-| success |<----------------------------+
   +---------+

~~~~
{: #st-sequence-test-status title="OAM sequence test state machine" artwork-align="center"}

# YANG Data Models for Scheduling OAM Tests

## YANG Model for Scheduling OAM Unitary Test

This module imports typedefs from {{!RFC9922}}, {{!RFC8528}} and {{!RFC9911}}, and it
uses references defined in {{?RFC8531}}, {{?RFC8532}}, {{?RFC9617}}, {{?RFC8913}},
{{?RFC8029}}, {{?RFC9107}}.

~~~~~~~~~~
<CODE BEGINS> file ietf-oam-unitary-test@2026-09-14.yang
{::include ./Yang/ietf-oam-unitary-test.yang}

<CODE ENDS>
~~~~~~~~~~

## YANG Model for OAM Sequence Test

This module imports typedefs from {{!RFC9922}}. For the model design overview, please
refer to {{oam-ts}}.

~~~~~~~~~~
<CODE BEGINS> file ietf-oam-test-sequence@2026-09-14.yang

{::include ./Yang/ietf-oam-test-sequence.yang}

<CODE ENDS>
~~~~~~~~~~

# Using Device Model Within OAM Scheduling Models

This section discusses the issues related to reusing device models already defined in
IETF within the context of scheduling OAM tests. There are two main approaches to
enable OAM scheduling models:

* Importing YANG model into the OAM scheduling models. This approach will copy the
  device model into the OAM unitary test model to enable the configuration and
  utilization of the desired OAM test. This approach requires recreating new YANG
  models for each new test type or variation of the device models.

* Schema-mount allows mounting a data model at a specified location of another
  (parent) schema. The main difference with importing the YANG modules is that
   they don't have to be prepared for mounting; any existing modules such as
   "ietf-twamp" can be mounted without any modifications.

The "test-type" leaf and the schema mount are complementary. The "test-type" leaf
(identityref to "test-type") explicitly indicates which OAM test type, and
thus which YANG module, is mounted at the "root" mount point for that "ne-config"
list entry. Each "ne-config" entry therefore pairs a test-type identity with the
corresponding mounted module configuration under "root", so that management
systems and implementations know which OAM module applies to that node. This
document defines the base identity "test-type" and a set of child
identities for OAM test type; YANG modules that augment "ietf-oam-unitary-test"
may define additional child identities derived from "test-type" for other
OAM test types.

As an example, we will use {{?RFC8913}}, which defines a YANG data model for
TWAMP, to illustrate how device models could be used in {{ex-create-twp-oam}}.

# Operational Considerations

## Conflict Resolution and Reporting Among Scheduled OAM Tasks

When multiple OAM tasks are scheduled to run concurrently or overlap in time,
conflicts may arise due to resource contention or operational constraints.
This document leverages the scheduling status groupings defined in the common
schedule YANG module (see {{!RFC9922}} A Common YANG Data Model for Scheduling])
to detect and report such conflicts.

The YANG models defined in this document (both for unitary test and sequence test)
use the unitary-test-status and sequence-test-status leaves to indicate the current
scheduling state of each OAM task. These leaves are of type identityref, allowing
extensible error reporting. If a conflict is detected (e.g., two tests require exclusive
access to the same resource at the same time), the server sets the corresponding
status to error or to a more specific error-cause identity derived from error:
resource-contention for resource conflicts, or priority based conflict for prioritization-related
conflicts {{oam-ut}}, {{oam-ts}}. This error-cause indication allows operators and
management systems to distinguish the reasons for the failure. Note that it is
intention to allow extensibility for the error codes rather than extend states in
the state machine.

Operators and management systems SHOULD monitor the scheduling status of OAM tasks
and take appropriate action if a conflict is reported.  To support deterministic
operations across heterogeneous multi-vendor environments, implementations SHOULD
perform a commit-time validation on multi-node configuration, e.g., if a scheduling
conflict (e.g., the number of schedule conflict exceeds the specific threshold) or
resource over-allocation is detectable a priori, the configuration commit SHOULD be
rejected by the server rather than accepted for delayed resolution. Another example
is when manually running OAM test is colliding with previously scheduled OAM tests,
we need to make sure to check the existence of schedule tests before running manual
OAM testing. In both examples, the conflict MUST be clearly reported via the YANG
model status leaves.

If a conflict cannot be caught a priori or occurs dynamically during runtime execution,
the server resolves the resource friction using a well-defined precedence model.
OAM task categories are prioritized according to the following operational hierarchy:

- On-Demand Troubleshooting: Manually triggered diagnostics designed to pinpoint
  live issues MUST take absolute precedence, overriding and preempting any scheduled
  or proactive monitoring sequences.

- Birth-Certificate/Verification Tests: Initial service activation verification
  sequences take secondary precedence, superseding background tasks but yielding
  to active troubleshooting if system resources are exhausted.

- Proactive SLA Supervision: Routine, recurring performance verification tests
  operate under lowest relative priority and may be systematically deferred,
  rescheduled, or canceled when high-priority tasks claim the required execution
  resources.

When an active test or upcoming schedule is modified or aborted by a higher-priority
operation, the server must update the corresponding unitary-test-status or
sequence-test-status leaf. It must also log the preempted event alongside an error
notification to ensure observability across the network management layer.
In addition, the preemption applies only to the OAM sessions being setup
using the YANG data models defined in this document, while other OAM sessions
being running on the devices through other mechanims should not be preempted
(e.g., through CLI or by configuring the device YANG data model directly)
to avoid operaetional impact on other OAM sessions.

## Coverage of Input Parameters and Output Results

The YANG models defined in this document are designed to schedule OAM tests at a
network-wide level. The input parameters required to configure and execute specific
OAM functions (such as test type, target, and configuration options) are referenced
or reused from the existing device-level OAM YANG models (e.g., {{?RFC8531}},
{{?RFC8532}}, {{?RFC8533}}, {{?RFC8913}}). This approach avoids duplication and
ensures consistency with established models.

Similarly, the output results of OAM tests such as test status, performance metrics,
and diagnostic information,are expected to be reported using the mechanisms and data
nodes defined in those foundational YANG modules. The scheduling models in this
document provide references to these output results and enable their collection and
correlation across multiple tests and devices, but do not redefine the detailed
input/output parameters of each OAM function.

In summary, this document focuses on the scheduling, coordination, and status tracking
of OAM tests, while relying on existing YANG models for the detailed specification of
test parameters and results.

## Use of the Managed Leaf

The "managed" leaf in each "ne-config" entry defaults to "true", meaning that the
orchestrator or controller hosting this model is expected to configure the device
OAM function through the "root" schema-mount point. The orchestrator or controller
can rely on the YANG Library (RFC 8525) to discover which structural OAM modules
are supported by a network element before scheduling tests.  This capability
discovery allows the orchestrator or controller to determine supported standard
schemas, such as TWAMP or ICMP, and works in conjunction with YANG Schema Mount
(RFC 8528) to dynamically mount native OAM modules into the scheduling framework.

Operators set "managed" to "false" when the OAM function on that network element is
configured outside this model, for example by a device CLI, a local script, or a
different controller. In that case, any attempt to access data below "root" fails
with error-tag "access-denied" and error-app-tag "oamut-not-managed", as specified
in the YANG module.

Scheduling of the unitary test or sequence test still applies when "managed" is
"false": time constraints and status reporting remain in this model, but the
device-level OAM configuration is not pushed through the mount point to support
smooth migration. Implementations that cannot disable mount access may keep
"managed" as a read-only value of "true".

## Performance impact and Operational Guidance for concurrent OAM task scheduling

Concurrent OAM task scheduling introduces significant resource strain across managed
devices. Management and orchestration systems need to make sure to have sufficient
resource before conducting those multiple concurrent OAM tasks. To plan capacity at
scale and safeguard network stability, implementations SHOULD adhere to the following
operational boundaries:

- Concurrency Limits: Devices SHOULD enforce limits on concurrent active tests to
  prevent CPU starvation. Active traffic per interface MUST be bounded to a minimal
  fraction (e.g., <1%) of link capacity. Network-wide tasks MUST be staggered using
  random jitter to avoid synchronized telemetry and processing spikes.

- Preemptive Control: Implementations SHOULD NOT rely solely on reporting
  resource-contention errors after a failure. Managed nodes SHOULD apply local rate
  limiting and preemptive traffic-shaping. If resource thresholds are approached,
  devices SHOULD automatically defer or back off pending tests, while prioritizing
  vital keep-alives over ad-hoc diagnostics.

- SLA and Windowing Considerations: High-frequency proactive supervision MUST use
  various different QoS markings to reflect real line-rate conditions without degrading
  SLAs. Bulk diagnostics SHOULD run at low priority. Routine supervision is suited for
  in-service periods, whereas intrusive OAM loopbacks {{ITU-T-Y1731}} and multi-path
  tracing SHOULD be restricted to maintenance windows, where false alarms must be
  suppressed.

## Impact on Security Operations

Centrally orchestrated and scheduled OAM tests introduce specific traffic
patterns—characterized by distinct timing, predictable volumes, and targeted path
probing—that differ from normal network traffic. Network operators MUST evaluate
the impact of these automated patterns on security operations systems:

- Anomaly Detection & IDS/IPS: Automated OAM traffic may trigger false positives in
  flow-based Intrusion Detection/Prevention Systems (IDS/IPS) or behavioral anomaly
  detectors, which might flag rapid, scheduled path probing as network scanning.
  Operators SHOULD configure security baseline policies to recognize authorized OAM
  orchestration boundaries or whitelist controlled test sources.

- Packet Capture & Parsing Observability: Centralized scheduling can significantly
  increase packet volume during test windows. Network monitoring tools, packet capture
  systems, and protocol parsing MUST be capable of identifying, parsing, and filtering
  these scheduled OAM packets. This ensures that synthetic test traffic does not
  overwhelm log storage, degrade packet processing performance, or obscure genuine
  malicious payloads hidden within traffic flows.

## Schedule Health Verification

Operators SHOULD follow a post-configuration validation checklist to verify
schedule health and configuration deployment. verification focuses on two
primary phases:

- Schedule Acceptance Verification: Operators must inspect the root schedule
  instance to ensure it has been successfully accepted by the controller. This
  is validated by verifying that the upcoming-occurrence leaf and status counters
  imported from the ietf-schedule module reflect a valid, upcoming execution
  timestamp rather than an error or inactive state.

- Mount Application Verification: Operators must verify that the OAM configuration
  nested under the schema mount root has been successfully propagated to each target
  network element (ne-id). This is achieved by querying the local state of the mounted
  OAM unitary test or sequence test modules on individual network elements to confirm
  that the configuration was applied correctly and the elements are primed for the
  upcoming schedule trigger.

## Operational Considerations for Auditing and Results Tracking

To support the accounting and auditing requirements described in Section 2.2 and
Section 2.3, the test results of the scheduling model including mounted device-level OAM
Test results (e.g., TWAMP Test results in {{ex-create-twp-oam}} ) or audit nodes
(i.e., ne-config list) should be associated with each schedule instance (e.g.,
'oam-unitary-test' or 'oam-sequence-test' list instance) to ensure that
automated audit tools and operators can seamlessly validate test execution, correlate
schedules with actual performance data, and maintain a verifiable audit trail.

# Security Considerations

This section is modeled after the template described in Section 3.7.1
of {{!RFC9907}}.

Both "ietf-oam-unitary-test " YANG module and "ietf-oam-sequence-test"
YANG module define data models that are designed to be accessed via
YANG-based management protocols, such as the Network Configuration Protocol
(NETCONF) {{!RFC6241}} and RESTCONF {{!RFC8040}}.  These YANG-based management
protocols (1) MUST use a secure transport layer (e.g., Secure Shell (SSH)
{{!RFC4252}}, TLS {{!RFC8446}}, and QUIC {{!RFC9000}}) and (2) MUST use
mutual authentication.

The Network Configuration Access Control Model (NACM) {{!RFC8341}}
provides the means to restrict access for particular NETCONF or
RESTCONF users to a preconfigured subset of all available NETCONF or
RESTCONF protocol operations and content.

There are a number of data nodes defined in this YANG module that are
writable/creatable/deletable (i.e., config true, which is the default).
These data nodes may be considered sensitive or vulnerable in some network
environments.  Write operations (e.g., edit-config) to these data nodes
without proper protection can have a negative effect on network operations.
The following subtrees and data nodes have particular sensitivities/vulnerabilities:

* /oamut:oam-unitary-tests/oamut:oam-unitary-test:
  This list specifies all the oam unitary test entries for network diagnosis procedures.
  Unauthorized write access to this list can allow intruders to modify the entries so
  as to forge an unitary test name that does not exist or maliciously delete an existing
  unitary test, which could be used to craft an attack.

* /oamts:oam-sequence-test/oamts:sequence-test:
  This list specifies all the oam sequence test entries for network diagnosis procedures.
  Unauthorized write access to this list can allow intruders to modify the entries so as
  to forge an sequence test name that does not exist or maliciously delete an existing
  sequence test, which could be used to craft an attack.

This YANG module uses groupings from other YANG modules that
define nodes that may be considered sensitive or vulnerable
in network environments.  Refer to the Security Considerations
of {{!RFC9922}} for information as to which nodes may
be considered sensitive or vulnerable in network environments.


# IANA Considerations

##  Updates to the IETF XML Registry for New YANG Module

   IANA is requested to register the following URI in the "ns" registry
   within the "IETF XML Registry" group {{!RFC3688}}.

~~~~
      URI: urn:ietf:params:xml:ns:yang:ietf-oam-unitary-test
      Registrant Contact: The IESG.
      XML: N/A, the requested URI is an XML namespace.

      URI: urn:ietf:params:xml:ns:yang:ietf-oam-sequence-test
      Registrant Contact: The IESG.
      XML: N/A, the requested URI is an XML namespace.
~~~~


##  Updates to the YANG Module Names Registry for New YANG Module

   IANA is requested to register the following YANG module in the "YANG
   Module Names" registry {{!RFC6020}} within the "YANG Parameters"
   registry group.

~~~~
      Name:       ietf-oam-unitary-test
      Maintained by IANA? N
      Namespace:  urn:ietf:params:xml:ns:yang:ietf-oam-unitary-test
      Prefix:     oamut
      Reference:  RFC XXXX

      Name:       ietf-oam-sequence-test
      Maintained by IANA? N
      Namespace:  urn:ietf:params:xml:ns:yang:ietf-oam-sequence-test
      Prefix:     oamts
      Reference:  RFC XXXX
~~~~

# Implementation Status

There are currently no known implementations of the YANG modules
defined in this document. This section is intended to track
implementation experience as it becomes available and is expected
to be removed if the document is published as an RFC.

# Acknowledgments
{:numbered="false"}

Thanks Joe Clark, Daniel King, Qiufang Ma, Italo Busi, Fung Lim, Xiao Min,
Saumya Dikshit for valuable review and comments.

The work of Luis M. Contreras has been partially supported by the  European Union’s
Horizon Program through the 6G DAta and ML operations automation via an end-to-end
AI framework (6G-DALI) Project under Grant 101192750.

--- back

# Examples {#examples}

This section includes a non-exhaustive list of examples to illustrate the use of
the models defined in this document.

## Create a TWAMP OAM test {#ex-create-twp-oam}

{{?RFC8913}} defines a YANG model for TWAMP. The following example demonstrates how
scheduled test results from mounted device models surface through NMDA retrieval from
the operational datastore. It shows a single OAM unitary test (one schedule, one
`unitary-test-status`) for a recurring TWAMP performance measurement. Two `ne-config`
entries target the session-sender and session-reflector nodes respectively; both use
`test-type` "twamp", with different mounted TWAMP subtrees under `root`. Within the
sender configuration, "Test1" and "Test2" are two `test-session` list entries in the
mounted TWAMP model on one node—they are not two unitary tests and not two sequence
steps. Separate unitary tests or sequence steps would be used only when each procedure
needs its own schedule or place in an ordered diagnosis workflow (for example, ping
then TWAMP).

This example uses the "twamp" identity defined in the ietf-oam-unitary-test module
(derived from "test-type"). The TWAMP device model configuration is mounted at the
"root" of each "ne-config" entry and has been applied in the operational datastore.

An example of a request message body to create a TWAMP OAM test is shown in
{{create-twp-oam}}. Session-Sender and Session-Reflector as expanded for illustrative
purposes. The TWAMP Test scheduled in this configuration is a one-hour performance
monitoring test that runs daily at 9 AM UTC. This test session is configured to start
on October 17, 2023, at 09:00 UTC and recur at the same time every day. The duration
of each test run is one hour, as specified by the unint32 format "3600", with the
test status marked as "configured". The test provides insight into network performance
by monitoring the selected parameters, allowing for the detection of any potential
degradations in service quality over time.

~~~~ json
{::include-fold ./json-examples/create-twp-oam.json}
~~~~
{: #create-twp-oam title="Example of a Message Body to Create a TWAMP OAM test"}

## Ping OAM Test Template

Ping OAM Test Template can be defined using YANG-based configuration template
specified in {{?I-D.tt-netmod-yang-config-templates}} as follows:

~~~~
<?xml version="1.0" encoding="utf-8"?>
<templates xmlns="urn:ietf:params:xml:ns:yang:ietf-config-template">
     <template>
       <id>oam-unitary-test-schedule</id>
       <content>
         <oam-unitary-tests xmlns="urn:example:oam-unitary-tests">
           <oam-unitary-test>
             <name>*ping</name>
             <ne-config>
	           <ne-id>eth*</ne-id>
             </ne-config>
             <period-start>2025-10-01T08:00:00Z</period-start>
              <frequency>hourly</frequency>
           </oam-unitary-test>
         </oam-unitary-tests>
       </content>
     </template>
</templates>
~~~~
{: #ex-oam-test-template title="Example of OAM Test Template Definition"}

Template application is indicated using the "apply-templates" metadata. For
example, the following OAM unitary tests configuration may be provided with
the container node "oam-unitary-tests" applying the template defined in
{{ex-oam-test-template}}.

As described in {{?I-D.tt-netmod-yang-config-templates}}, a template node
can be overriden by having its value changed, but it can't be deleted.

As an example of overriding a node in a template, a client may configure
physically present OAM Unitary Tests "lsp-ping", "ip-ping" and
"srmpls-ping" inheriting the template defined in {{ex-oam-test-template}},
but the "ne-id" value of "srmpls-ping" needs to be "203.0.113.4":

~~~~
   <?xml version="1.0" encoding="utf-8"?>
   <oam-unitary-tests xmlns="urn:example:interface"
            xmlns:ct="urn:ietf:params:xml:ns:yang:ietf-config-template"
            ct:apply-templates="oam-unitary-test-schedule">
            <oam-unitary-test>
              <name>lsp-ping</name>
			  <ne-config>
			     <ne-id>eth0</ne-id>
				 <managed>true</managed>
				 ...
			  </ne-config>
            </oam-unitary-test>
            <oam-unitary-test>
              <name>ip-ping</name>
            </oam-unitary-test>
            <oam-unitary-test>
              <name>srmpls-ping</name>
			  	 <ne-config>
			     <ne-id>203.0.113.4</ne-id>
				 ...
			  </ne-config>
            </oam-unitary-test>
   </oam-unitary-tests>
~~~~
{: #ex-apply-oam-test-template title="Example of Applying OAM Test Template"}

And the above OAM Unitary Tests configuration renders the following
expanded configuration:

~~~~
<?xml version="1.0" encoding="utf-8"?>
   <oam-unitary-tests xmlns="urn:example:interface"
            xmlns:ct="urn:ietf:params:xml:ns:yang:ietf-config-template">
            <oam-unitary-test>
              <name>lsp-ping</name>
			  <ne-config>
			     <ne-id>eth0</ne-id>
				 <managed>true</managed>
				 ...
			  </ne-config>
			  <period-start>2025-10-01T08:00:00Z</period-start>
              <frequency>hourly</frequency>
            </oam-unitary-test>
            <oam-unitary-test>
              <name>ip-ping</name>
			   <ne-config>
			     <ne-id>eth1</ne-id>
				 <managed>true</managed>
				 ...
			  </ne-config>
			  <period-start>2025-10-01T08:00:00Z</period-start>
              <frequency>hourly</frequency>
            </oam-unitary-test>
            <oam-unitary-test>
              <name>srmpls-ping</name>
			  	 <ne-config>
			     <ne-id>203.0.113.4</ne-id>
				 ...
			  </ne-config>
            </oam-unitary-test>
   </oam-unitary-tests>
~~~~

# Change between Revision

  v10 - v11

  * Clarify the relationship between OAM unitary test and OAM sequence test;

  * Clarify TWAMP Appendix example (multi-node and multi-session within one unitary test);

  v07 - v08
  * Change ne-id data type to inet:host;

  * Add Child identities for unitary-test-type;

  * Add references for imported types and used reference in the YANG model section;

  * Change recurrence-basic to recurrence-utc;

  * Point counter wrapp-around to RFC9922;

  * Explain when operators set managed to false;

  * Align stop transitions in unitary and sequence state machines;

  * Operational Consideration Update;

  * Sample OAM Test Scheduling Network Model Usage;

  v06 - v07

  * Some Editorial changes based on Hansai's comments;

  * Add schedule status descrption in the section OAM Unitary Test;

  * Change temporal parameter into YANG statement;

  * Change to Both Frequency and Interval are required;

  * Fix indentation issue based on Hansai's comments;

  * Fix indentation issue based on Hansai's comments;

  * Change two yang module prefixes;

  * Follow Security Considerations template defined by RFC 9907;

  * OAM Teminology Consistency;

  * Fix ne-id description;
