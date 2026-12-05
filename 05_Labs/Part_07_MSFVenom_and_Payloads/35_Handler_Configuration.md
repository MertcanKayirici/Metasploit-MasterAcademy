
# Lab 35 — Handler Configuration

## Overview

A handler is a Metasploit component responsible for managing communication associated with a compatible payload.

In a controlled security assessment, understanding handler configuration helps analysts interpret payload architecture, identify configuration dependencies, and document expected communication behavior.

This laboratory focuses on handler concepts, configuration terminology, compatibility, and defensive assessment.

**Safety boundary:** No payloads will be generated, no handlers or listeners will be started, and no connections will be established.

## Learning Objectives

By the end of this laboratory, you should be able to:

- Explain the purpose of a Metasploit handler.
- Understand the relationship between handlers and payloads.
- Distinguish handler configuration concepts.
- Recognize common networking terminology.
- Identify configuration compatibility requirements.
- Document handler-related assessment findings safely.

## 1. Understanding Handlers

A handler is responsible for managing a communication channel associated with a compatible payload.

In Metasploit, handler functionality is commonly associated with exploit and payload workflows.

Conceptually, a handler may be responsible for:

- Waiting for an expected communication event.
- Processing a compatible connection.
- Associating communication with the appropriate payload context.
- Establishing a framework session when the relevant conditions are met.

A handler does not independently create a payload. It operates as part of a larger payload communication architecture.

### 1.1 Handler and Payload Relationship

The relationship can be represented conceptually:

```text
Payload Component
       |
       | Communication expectation
       v
Network Environment
       |
       | Authorized communication
       v
Handler Component
       |
       v
Metasploit Session Management
```

This is an architectural overview, not an execution procedure.

### 1.2 Handler vs. Payload

| Component | Responsibility |
|---|---|
| Payload | Defines the behavior and communication characteristics of a payload |
| Handler | Manages compatible communication associated with a payload |
| Session | Represents an established interactive or managed connection |
| Msfconsole | Provides the interactive Metasploit interface |

These components are related but serve different purposes.

## 2. Handler Architecture

A handler's behavior depends on the selected payload architecture and its communication model.

Important considerations include:

- Payload compatibility.
- Communication protocol.
- Network addressing.
- Port configuration.
- Session type.
- Operating-system compatibility.
- Network restrictions.

A configuration mismatch can prevent expected communication from occurring.

### 2.1 Reverse and Bind Communication Models

Metasploit payloads can use different communication models.

| Model | Conceptual description |
|---|---|
| Reverse | The payload initiates communication toward a designated endpoint |
| Bind | The payload exposes a communication endpoint that another system can contact |

These models describe connection direction.

They do not establish authorization or prove that a communication attempt is legitimate.

### 2.2 Network Direction

The communication model affects network requirements.

For example, network security teams may need to review:

- Outbound connection restrictions.
- Inbound connection restrictions.
- Firewall rules.
- Network segmentation.
- Routing.
- Proxy behavior.
- Monitoring and alerting.

This review should be conducted using approved network documentation and defensive monitoring data.

## 3. Handler Configuration Concepts

Handler configuration involves several important terms.

This section explains their meaning without providing an operational listener configuration.

### 3.1 Payload Selection

A handler must be compatible with the relevant payload architecture.

Compatibility considerations include:

- Payload family.
- Platform.
- Architecture.
- Communication model.
- Session type.

Selecting incompatible components can prevent the expected workflow from functioning.

### 3.2 Local Address

A local address identifies the network interface or endpoint associated with a communication component.

In network documentation, an address may represent:

- A loopback interface.
- A private network interface.
- A designated assessment interface.
- A routed network endpoint.

The appropriate address depends on the authorized assessment architecture.

### 3.3 Local Port

A port identifies a communication endpoint associated with a network service or application.

A handler's port requirements should be reviewed against:

- Existing services.
- Firewall policy.
- Network ownership.
- Port allocation.
- Approved assessment scope.

A port number alone does not identify the application or prove that a service is legitimate.

### 3.4 Communication Protocol

A communication protocol defines how systems exchange information.

Common networking protocols include:

- TCP
- UDP
- HTTP
- HTTPS

Protocol selection influences network compatibility and monitoring requirements.

### 3.5 Session Type

The session type describes the kind of framework interaction associated with a payload.

Examples include:

- Command-shell sessions.
- Meterpreter sessions.
- Other framework-supported session types.

Different session types expose different capabilities and should be evaluated according to the assessment scope.

## 4. Configuration Compatibility

A handler configuration should be evaluated as a complete set of related properties.

| Property | Review question |
|---|---|
| Payload | Is the payload family compatible? |
| Platform | Does the platform match the intended environment? |
| Architecture | Is the processor architecture compatible? |
| Communication model | Is the expected connection direction understood? |
| Protocol | Is the protocol supported by the assessment design? |
| Address | Does the documented endpoint belong to the approved scope? |
| Port | Is the port approved and available? |
| Session type | Is the expected session type documented? |
| Network policy | Are the communication requirements authorized? |

A configuration should not be considered valid merely because individual values appear correct.

The full architecture must be reviewed.

## 5. Understanding Network Restrictions

Network controls can influence handler communication.

### 5.1 Firewall Restrictions

Firewalls control traffic according to security policy.

Relevant restrictions may include:

- Inbound traffic rules.
- Outbound traffic rules.
- Source and destination restrictions.
- Protocol restrictions.
- Port restrictions.

### 5.2 Network Address Translation

Network Address Translation (NAT) modifies address information as traffic crosses network boundaries.

NAT can affect communication between systems located on different networks.

When documenting an assessment, distinguish:

- Internal interface addresses.
- External addresses.
- Translated addresses.
- Routing boundaries.

### 5.3 Proxy and Segmentation

Enterprise networks may use proxies and segmented network zones.

These controls can affect:

- Communication paths.
- Visibility.
- Allowed protocols.
- Access between network segments.

Do not bypass these controls as part of this laboratory.

## 6. Defensive Monitoring

Handler-related communication may produce network and endpoint telemetry.

Security teams can review:

- Unexpected listening services.
- Unusual outbound connections.
- Unexpected destination ports.
- Unknown processes communicating over the network.
- Firewall allow and deny events.
- Endpoint Detection and Response alerts.
- Network Detection and Response events.

### 6.1 Example Monitoring Record

| Field | Example value |
|---|---|
| Event ID | NET-1001 |
| Source host | LAB-CLIENT-01 |
| Destination host | LAB-UNKNOWN-01 |
| Protocol | TCP |
| Destination port | 0000 |
| Event category | Unexpected network communication |
| Detection source | Network monitoring |
| Status | Requires investigation |

The values above are illustrative. They do not describe a real communication event.

### 6.2 Investigation Questions

An analyst should ask:

1. Which process initiated the communication?
2. Is the destination known and approved?
3. Does the communication match documented system behavior?
4. Was the activity authorized?
5. Are there related endpoint or firewall events?
6. Is the event isolated or part of a larger pattern?

## 7. Safe Practical Exercise — Handler Architecture Review

### Exercise A: Identify Handler Concepts

Complete the table.

| Term | Your explanation |
|---|---|
| Handler | |
| Payload | |
| Session | |
| Reverse communication | |
| Bind communication | |
| Local address | |
| Local port | |
| Communication protocol | |

### Exercise B: Review a Fictional Configuration Record

The following record is fictional and intentionally incomplete.

| Property | Recorded value |
|---|---|
| Assessment ID | HND-001 |
| Payload family | Not recorded |
| Platform | Linux |
| Architecture | x64 |
| Communication model | Reverse |
| Protocol | TCP |
| Local address | Not recorded |
| Local port | Not recorded |
| Session type | Not recorded |
| Authorization | Pending |

Answer the following questions:

1. Which fields are missing?
2. Why is the payload family important?
3. Why must the communication endpoint be documented?
4. Can this record be approved while authorization is pending?
5. What evidence should be collected before the configuration is considered complete?

### Exercise C: Network Policy Review

Review this fictional scenario:

A security team is documenting an authorized internal assessment. Its network policy restricts unexpected outbound communication and records all denied connection attempts.

Prepare a short review addressing:

- Which policy restrictions are relevant?
- Which monitoring sources should be consulted?
- How should unexpected traffic be classified?
- What information should be included in the assessment report?

Do not attempt to establish a connection or change firewall rules.

## 8. Common Troubleshooting Concepts

The following table describes common conceptual causes of handler-related issues.

| Issue | Possible explanation |
|---|---|
| Payload incompatibility | Payload and handler expectations do not match |
| Address mismatch | Documented endpoint does not match the intended network interface |
| Port conflict | Another service already uses the required port |
| Firewall restriction | Network policy blocks the communication |
| Routing issue | The communication path is unavailable |
| Protocol mismatch | Components expect different communication protocols |
| Session not established | One or more required communication conditions were not met |
| Incorrect scope | The documented endpoint is outside the authorized assessment boundary |

Troubleshooting should begin with documentation and configuration review.

Do not bypass network controls or expand the assessment scope to resolve a configuration issue.

## 9. Reporting Template

Use this template when documenting a handler-related architecture review.

### Handler Assessment Record

| Field | Value |
|---|---|
| Assessment ID | |
| Assessment scope | |
| Authorization reference | |
| Payload family | |
| Platform | |
| Architecture | |
| Communication model | |
| Protocol | |
| Endpoint documentation | |
| Session type | |
| Network restrictions | |
| Monitoring sources | |
| Compatibility status | |
| Analyst notes | |
| Final assessment | |

### Findings Summary

**Observation:**

Describe the configuration or architectural condition.

**Evidence:**

List the approved documentation and monitoring records reviewed.

**Impact:**

Explain the potential technical or operational consequence.

**Recommendation:**

Provide a safe corrective or documentation action.

## 10. Knowledge Check

1. What is the primary responsibility of a Metasploit handler?
2. Does a handler independently generate a payload?
3. What is the relationship between a payload and a handler?
4. What is the difference between reverse and bind communication models?
5. Why is architecture compatibility important?
6. What does a local address represent?
7. Why should port allocation be reviewed?
8. How can firewall restrictions affect network communication?
9. What is the purpose of network monitoring?
10. Why should an incomplete handler record not be treated as approved?
11. What is the difference between a handler and a session?
12. Why must all assessment communication remain within the authorized scope?

## 11. Completion Checklist

- [ ] Understood the purpose of a handler.
- [ ] Distinguished payloads, handlers, and sessions.
- [ ] Understood reverse and bind communication concepts.
- [ ] Identified important configuration properties.
- [ ] Reviewed platform and architecture compatibility.
- [ ] Understood network address and port terminology.
- [ ] Reviewed firewall and NAT concepts.
- [ ] Identified relevant monitoring sources.
- [ ] Completed the fictional configuration review.
- [ ] Completed the network policy exercise.
- [ ] Prepared a handler assessment record.
- [ ] Answered the knowledge check.

## 12. References

- [Rapid7 — Metasploit Documentation](https://docs.metasploit.com/)
- [Rapid7 — How Payloads Work](https://docs.metasploit.com/docs/using-metasploit/basics/how-payloads-work.html)
- [Rapid7 — Working with Payloads](https://docs.metasploit.com/docs/using-metasploit/basics/working-with-payloads.html)
- [MITRE ATT&CK — Command and Control](https://attack.mitre.org/tactics/TA0011/)
- [NIST — Guide to Intrusion Detection and Prevention Systems](https://csrc.nist.gov/pubs/sp/800/94/final)

---

## Next Laboratory

**Lab 36 — Payload Troubleshooting**

The final laboratory in this section focuses on identifying payload-related compatibility problems, reviewing artifact handling issues, and documenting troubleshooting findings without executing or deploying payloads.

---

<p align="center">
  <strong>METASPLOIT MASTER ACADEMY</strong><br>
  Learn • Exploit • Analyze • Master
</p>
