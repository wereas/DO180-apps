# Roles and Responsibilities — Apache NiFi Secure Configuration and Hardening

> **Drop-in section.** This content is written to be inserted into
> `docs/security/templates/secure-configuration-hardening-guide-nifi.md`
> (typically after the *Scope* / *Overview* section and before the first control
> domain). Heading levels assume the parent guide uses `#` for the document
> title; adjust one level if your template differs.

## 1. Purpose

This section defines **who does what** for the secure configuration, hardening,
and ongoing operation of Apache NiFi. Hardening controls only hold if a named
owner is accountable for applying them, a named party verifies them, and both
know the timescales they are working to. Every control elsewhere in this guide
maps to one of the responsibility areas in §4.

## 2. Role definitions

| Role | Definition | Typical holder |
| --- | --- | --- |
| **Service Owner** | Accountable for the NiFi service overall: budget, risk acceptance, prioritisation of remediation, and sign-off on the hardening baseline. | Product / platform owner |
| **NiFi Platform Administrator** | Day-to-day operation of NiFi and its cluster: installs, upgrades, `nifi.properties` and related configuration, node health, repository management. | Platform / middleware team |
| **Infrastructure & OS Engineering** | Host build, OS and container base image hardening, kernel and package patching, filesystem permissions, host firewall, time sync. | Infrastructure team |
| **Security Engineering** | Owns the hardening baseline itself, CVE triage and severity assignment, control design, and independent verification of compliance. | Security engineering |
| **Identity & Access Management (IAM)** | Identity provider integration (LDAP/AD, OIDC/SAML, Kerberos), group lifecycle, and the authoritative source of user and group membership. | IAM team |
| **PKI / Certificate Authority** | Issuance, renewal, and revocation of TLS certificates used for cluster, site-to-site, and UI/API endpoints; CA trust chain management. | PKI team |
| **Secrets Management Owner** | Custody of the sensitive properties key, keystore and truststore passwords, and credentials consumed by Controller Services. | Security engineering / vault team |
| **Data Flow Developer / Flow Owner** | Designs and maintains individual dataflows, processor and Controller Service configuration within an assigned Process Group, and the data classification of what flows through it. | Application / data engineering teams |
| **Security Operations Centre (SOC)** | Monitors NiFi bulletins, audit, and provenance telemetry in the SIEM; detects, triages, and declares security incidents. | SOC |
| **Change Advisory Board (CAB)** | Reviews and authorises changes to production NiFi configuration and flows under the change management process. | Change management |
| **Compliance & Audit** | Periodic assurance that the deployed configuration matches this guide; evidence collection for internal and external audit. | GRC / internal audit |
| **Vendor / Third-Party Support** | Contracted support for the NiFi distribution and any commercial add-ons; source of hotfixes and advisories. | Support vendor |

> Roles are **functions, not headcount**. In a small team one person may hold
> several roles, but the *Accountable* party for a responsibility area must never
> be the same individual who performs the independent verification of it.

## 3. RACI legend

| Code | Meaning |
| --- | --- |
| **R** | *Responsible* — performs the work. |
| **A** | *Accountable* — single owner, signs off, answers for the outcome. |
| **C** | *Consulted* — provides input before the work is done. |
| **I** | *Informed* — notified of the outcome. |

## 4. Responsibility areas

### 4.1 Patching and vulnerability management

Covers the whole stack beneath and inside NiFi, not just the NiFi release.

| Component | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Apache NiFi release upgrades (major/minor/patch) | NiFi Platform Administrator | Service Owner | Security Engineering, Flow Owners | SOC, CAB |
| JVM / JDK runtime patching | NiFi Platform Administrator | Service Owner | Infrastructure & OS Engineering | Security Engineering |
| Host OS and container base image patching | Infrastructure & OS Engineering | Infrastructure & OS Engineering | NiFi Platform Administrator | Service Owner |
| Embedded / external ZooKeeper patching | NiFi Platform Administrator | Service Owner | Infrastructure & OS Engineering | SOC |
| Bundled and custom NAR / third-party library CVEs | NiFi Platform Administrator | Security Engineering | Flow Owners (custom NARs) | Service Owner |
| CVE intake, triage, and severity assignment | Security Engineering | Security Engineering | NiFi Platform Administrator, Vendor Support | Service Owner |
| Emergency (out-of-band) patch authorisation | Security Engineering | Service Owner | CAB | All roles |

**Remediation targets** — adjust to your organisation's vulnerability standard:

| Severity | Assessment | Remediation in production |
| --- | --- | --- |
| Critical (CVSS 9.0–10.0) or actively exploited | 24 hours | 7 calendar days |
| High (7.0–8.9) | 3 business days | 30 calendar days |
| Medium (4.0–6.9) | 10 business days | 90 calendar days |
| Low (0.1–3.9) | Next review cycle | Next scheduled maintenance window |

**Standing obligations**

- Security Engineering subscribes to and monitors the Apache NiFi security
  advisory list and vendor advisories; the NiFi Platform Administrator confirms
  applicability to the deployed version and configuration.
- No patch reaches production without passing through non-production first,
  except under the emergency path authorised by the Service Owner.
- Where a patch cannot be applied within target, the exception process in §4.11
  applies — a missed target is a recorded risk, never a silent one.

### 4.2 Secure configuration and configuration change management

| Activity | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Define and maintain the hardening baseline (this guide) | Security Engineering | Security Engineering | NiFi Platform Administrator, Service Owner | All roles |
| Apply baseline to `nifi.properties`, `authorizers.xml`, `login-identity-providers.xml`, `state-management.xml`, `bootstrap.conf` | NiFi Platform Administrator | NiFi Platform Administrator | Security Engineering | Service Owner |
| Host-level hardening (service account, file ownership and modes, umask, host firewall, disabled shells) | Infrastructure & OS Engineering | Infrastructure & OS Engineering | NiFi Platform Administrator | Security Engineering |
| Raise a change request for any configuration change | Requesting party | NiFi Platform Administrator | Security Engineering | CAB |
| Security review of change requests touching authn/authz, TLS, or exposed endpoints | Security Engineering | Security Engineering | NiFi Platform Administrator | CAB |
| Authorise production configuration changes | CAB | Service Owner | Security Engineering | All roles |
| Configuration drift detection and reporting | Security Engineering | Security Engineering | NiFi Platform Administrator | Service Owner |
| Remediate detected drift | NiFi Platform Administrator | NiFi Platform Administrator | Security Engineering | Service Owner |
| Version control of configuration and flow definitions (e.g. NiFi Registry, Git) | NiFi Platform Administrator | NiFi Platform Administrator | Flow Owners | Security Engineering |

**Standing obligations**

- Configuration is changed through the managed pipeline, not by hand-editing
  files on a node. Manual edits made during an incident are reconciled back into
  version control before the incident is closed.
- Drift is assessed at least **weekly** in production and after every deployment.
- Every change record names the control(s) in this guide it affects, so audit
  can trace a configuration state back to an authorisation.

### 4.3 Certificate, key, and TLS lifecycle

| Activity | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Issue and renew node, cluster, and site-to-site certificates | PKI / Certificate Authority | PKI / Certificate Authority | NiFi Platform Administrator | Service Owner |
| Install certificates into keystores and truststores | NiFi Platform Administrator | NiFi Platform Administrator | PKI | Security Engineering |
| Maintain expiry monitoring and renewal alerting | NiFi Platform Administrator | NiFi Platform Administrator | SOC | Service Owner |
| Define approved TLS versions and cipher suites | Security Engineering | Security Engineering | NiFi Platform Administrator | All roles |
| Revoke compromised certificates | PKI | Security Engineering | NiFi Platform Administrator | SOC, Service Owner |

Renewal is initiated no later than **30 days** before expiry. Certificate expiry
in production is treated as an availability incident *and* a process failure —
both a fix and a root cause are required.

### 4.4 Identity, authentication, and authorisation

| Activity | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Identity provider integration (LDAP/AD, OIDC, SAML, Kerberos) | IAM | IAM | NiFi Platform Administrator | Security Engineering |
| Group creation and membership lifecycle (joiners/movers/leavers) | IAM | IAM | Flow Owners | Service Owner |
| NiFi global and component access policy configuration | NiFi Platform Administrator | Service Owner | Security Engineering, Flow Owners | Compliance & Audit |
| Process Group–level policy assignment | Flow Owner | Flow Owner | NiFi Platform Administrator | Security Engineering |
| Administrator / initial admin identity control | NiFi Platform Administrator | Service Owner | Security Engineering | Compliance & Audit |
| Periodic access recertification | Service Owner | Service Owner | IAM, Flow Owners | Compliance & Audit |
| Break-glass account custody and use review | Security Engineering | Service Owner | NiFi Platform Administrator | SOC, Compliance & Audit |

Access is granted to **groups, never to individuals**, and follows least
privilege. Recertification runs **quarterly** for privileged access and
**semi-annually** for standard access.

### 4.5 Secrets management

| Activity | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Custody and rotation of the sensitive properties key | Secrets Management Owner | Security Engineering | NiFi Platform Administrator | Service Owner |
| Keystore / truststore password custody | Secrets Management Owner | Security Engineering | NiFi Platform Administrator | — |
| Credentials inside Controller Services (databases, brokers, object stores, APIs) | Flow Owner | Flow Owner | Secrets Management Owner | Security Engineering |
| Enforce no plaintext secrets in flow definitions, variables, or version control | Flow Owner | Security Engineering | NiFi Platform Administrator | Service Owner |
| Emergency secret rotation after suspected exposure | NiFi Platform Administrator | Security Engineering | Secrets Management Owner, Flow Owners | SOC, Service Owner |

Routine rotation follows the organisation's secrets standard; exposure-driven
rotation begins **immediately on suspicion**, without waiting for confirmation.

### 4.6 Logging, monitoring, and audit

| Activity | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Configure application, bulletin, and user/audit log output | NiFi Platform Administrator | NiFi Platform Administrator | Security Engineering | SOC |
| Forward logs and provenance events to the SIEM | NiFi Platform Administrator | SOC | Security Engineering | Service Owner |
| Define detection use cases and alert thresholds | SOC | SOC | Security Engineering, Flow Owners | Service Owner |
| Triage security alerts | SOC | SOC | NiFi Platform Administrator | Service Owner |
| Log retention configuration and evidence preservation | NiFi Platform Administrator | Compliance & Audit | Security Engineering, SOC | Service Owner |
| Confirm provenance repository does not retain sensitive content beyond policy | Flow Owner | Security Engineering | NiFi Platform Administrator | Compliance & Audit |

### 4.7 Backup, restore, and disaster recovery

| Activity | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Back up `flow.json.gz` / `flow.xml.gz`, configuration, and keystores | NiFi Platform Administrator | NiFi Platform Administrator | Infrastructure & OS Engineering | Service Owner |
| Protect backups (encryption at rest, restricted access) | Infrastructure & OS Engineering | Security Engineering | Secrets Management Owner | Service Owner |
| Restore testing and documented recovery runbook | NiFi Platform Administrator | Service Owner | Infrastructure & OS Engineering, Flow Owners | Compliance & Audit |
| Declare and lead disaster recovery invocation | Service Owner | Service Owner | NiFi Platform Administrator, SOC | All roles |

Restore is **tested at least annually** and after any change to the cluster
topology or repository layout. An untested backup is not a control.

### 4.8 Support model and escalation

| Tier | Scope | Owner | Target response |
| --- | --- | --- | --- |
| **Tier 1** | Monitoring alerts, first triage, known-error runbooks, restarts | Service Desk / SOC | 15 minutes (P1), 1 hour (P2) |
| **Tier 2** | NiFi platform faults, cluster and node issues, configuration correction | NiFi Platform Administrator | 30 minutes (P1), 4 hours (P2) |
| **Tier 3** | Flow logic defects, processor and Controller Service configuration | Flow Owner | 1 hour (P1), 1 business day (P2) |
| **Tier 3 (security)** | Suspected compromise, authn/authz failure, exposed data | Security Engineering + SOC | Immediate, per incident response plan |
| **Tier 4** | Product defects, hotfix requests, escalations beyond internal capability | Vendor / Third-Party Support | Per support contract |

| Activity | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Maintain on-call rota and contact list | NiFi Platform Administrator | Service Owner | SOC | All roles |
| Maintain runbooks for known errors | NiFi Platform Administrator | NiFi Platform Administrator | Flow Owners | Service Desk |
| Declare a security incident | SOC | Security Engineering | NiFi Platform Administrator | Service Owner |
| Lead security incident response | Security Engineering | Security Engineering | NiFi Platform Administrator, Flow Owners | Service Owner, Compliance & Audit |
| Raise and manage vendor support cases | NiFi Platform Administrator | Service Owner | Security Engineering | — |
| Post-incident review and corrective actions | Service Owner | Service Owner | All involved roles | Compliance & Audit |

**Escalation path:** Tier 1 → Tier 2 → Tier 3 → Service Owner → Vendor.
Any tier may escalate **directly** to Security Engineering and the SOC when
compromise is suspected; the tiered path is for faults, not for security events.

### 4.9 Dataflow development and deployment

| Activity | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Flow design against the secure design standards in this guide | Flow Owner | Flow Owner | Security Engineering | NiFi Platform Administrator |
| Data classification of flow contents | Flow Owner | Service Owner | Security Engineering | Compliance & Audit |
| Custom processor / NAR development and dependency hygiene | Flow Owner | Flow Owner | Security Engineering | NiFi Platform Administrator |
| Approve custom NARs for production deployment | Security Engineering | NiFi Platform Administrator | Flow Owner | Service Owner |
| Promote flows between environments | Flow Owner | NiFi Platform Administrator | CAB | Service Owner |

Scripted processors (`ExecuteScript`, `ExecuteProcess`, `ExecuteStreamCommand`)
and any processor that accepts arbitrary expressions are treated as elevated
risk and require Security Engineering review before production use.

### 4.10 Assurance, review, and audit

| Activity | Responsible | Accountable | Frequency |
| --- | --- | --- | --- |
| Baseline compliance scan of deployed configuration | Security Engineering | Security Engineering | Monthly |
| Vulnerability scan of hosts, images, and dependencies | Security Engineering | Security Engineering | Weekly |
| Penetration test / security assessment | Security Engineering (or external) | Service Owner | Annually, and after major architectural change |
| Access recertification (see §4.4) | Service Owner | Service Owner | Quarterly / semi-annually |
| Review of this guide and its role assignments | Security Engineering | Security Engineering | Annually, or on material change |
| Audit evidence collection and retention | Compliance & Audit | Compliance & Audit | Per audit calendar |

### 4.11 Exceptions and risk acceptance

| Activity | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Raise an exception request against a control in this guide | Requesting party | NiFi Platform Administrator | Security Engineering | Service Owner |
| Assess residual risk and propose compensating controls | Security Engineering | Security Engineering | NiFi Platform Administrator, Flow Owner | Service Owner |
| Accept residual risk | Service Owner | Service Owner | Security Engineering | Compliance & Audit |
| Track exceptions to expiry and re-review | Security Engineering | Security Engineering | — | Service Owner, Compliance & Audit |

Every exception carries a **named accepting owner, a documented compensating
control, and an expiry date**. Exceptions do not roll over silently; an expiring
exception is either remediated or re-accepted on the record.

### 4.12 Documentation, training, and handover

| Activity | Responsible | Accountable |
| --- | --- | --- |
| Keep this guide current with the deployed NiFi version | Security Engineering | Security Engineering |
| Keep runbooks and architecture diagrams current | NiFi Platform Administrator | NiFi Platform Administrator |
| Secure-flow-design training for Flow Owners | Security Engineering | Service Owner |
| Onboarding and offboarding of role holders | Service Owner | Service Owner |
| Handover on role change, including secret and key custody transfer | Outgoing role holder | Service Owner |

## 5. Role assignment record

Complete this table per environment and keep it with the deployment record.
Named individuals, not just team names — an unnamed owner is an unowned control.

| Role | Environment | Primary (name / contact) | Deputy (name / contact) | Last reviewed |
| --- | --- | --- | --- | --- |
| Service Owner | Production | | | |
| NiFi Platform Administrator | Production | | | |
| Infrastructure & OS Engineering | Production | | | |
| Security Engineering | Production | | | |
| IAM | Production | | | |
| PKI / Certificate Authority | Production | | | |
| Secrets Management Owner | Production | | | |
| Flow Owner(s) | Production | | | |
| SOC | Production | | | |
| Vendor Support (contract ref.) | Production | | | |

## 6. Section ownership

| Field | Value |
| --- | --- |
| Owner of this section | Security Engineering |
| Approver | Service Owner |
| Review cycle | Annual, or on material change to the NiFi deployment, org structure, or support contract |
| Last reviewed | _to be completed_ |
| Next review due | _to be completed_ |
