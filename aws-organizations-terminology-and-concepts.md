# Terminology and Concepts for AWS Organizations
*[[Based on Amazon Web Services](references/raw-terminology-and-concepts-for-aws-organizations)]*

## Introduction

Managing cloud infrastructure within a single AWS account inevitably creates broad blast radiuses, opaque billing, and conflicting security permissions. AWS Organizations provides a centralized governance and management framework that aggregates multiple AWS accounts into an administrative, hierarchical tree structure. 

By separating workloads into dedicated accounts grouped under Organizational Units (OUs), organizations can implement scalable isolation boundaries. AWS Organizations pairs multi-account management with centralized consolidated billing and policy-based governance—differentiating between principal-centric authorization guardrails (Service Control Policies), resource-centric access boundaries (Resource Control Policies), and centralized service configuration baselines (Declarative Policies).

---

## Main Points

### 1. Hierarchical Structural Primitives

AWS Organizations models an enterprise cloud footprint as a directed, tree-like hierarchy:

```
                          ┌──────────────────────────┐
                          │   Root (Management Acct) │
                          └─────────────┬────────────┘
                                        │
                 ┌──────────────────────┴──────────────────────┐
                 ▼                                             ▼
       ┌──────────────────┐                          ┌──────────────────┐
       │ Core Services OU │                          │   Workloads OU   │
       └─────────┬────────┘                          └─────────┬────────┘
                 │                                             │
         ┌───────┴───────┐                             ┌───────┴───────┐
         ▼               ▼                             ▼               ▼
  ┌────────────┐  ┌────────────┐                 ┌───────────┐   ┌───────────┐
  │ Log Archive│  │  Security  │                 │ Prod OU   │   │ Dev OU    │
  │  Account   │  │  Account   │                 └─────┬─────┘   └─────┬─────┘
  └────────────┘  └────────────┘                       │               │
                                                       ▼               ▼
                                                  ┌─────────┐     ┌─────────┐
                                                  │ Prod-App│     │ Dev-App │
                                                  │ Account │     │ Account │
                                                  └─────────┘     └─────────┘
```

*   **Organization:** The top-level collection of accounts, OUs, and policies managed centrally under a unified management account.
*   **Root:** The single, top-most container in the hierarchy automatically created upon organization initialization. Located within the management account, it acts as the origin point for all subordinate OUs and accounts.
*   **Organizational Unit (OU):** A logical container for grouping AWS accounts or child OUs. 
    *   *Nesting Depth:* OUs can be nested up to **five levels deep** below the root (excluding leaf accounts).
    *   *Inheritance:* Nested OUs automatically inherit policies applied to ancestor OUs in addition to directly attached policies, enabling granular division of environments (e.g., separating production from pre-production workloads).
*   **AWS Account:** The foundational container and security isolation boundary for AWS cloud resources. An account provides separate billing boundaries, blast radius containment, and access scoping. Accounts are distinct from IAM identities (users and roles), which reside *inside* accounts.

---

### 2. Account Archetypes & Operational Delegation

AWS Organizations defines two account archetypes and an administrative delegation mechanism:

| Dimension | Management Account | Member Account | Delegated Administrator |
| :--- | :--- | :--- | :--- |
| **Role & Purpose** | Org creator, ultimate owner, master payer | Workload & application container | Member account assigned specific administrative scope |
| **Permissions** | Full administrative control over hierarchy & policies | Scoped to local account resources & delegated tasks | Service-specific admin or Org policy admin |
| **Policy Enforcement** | **Exempt** from authorization guardrails (SCPs/RCPs) | Subject to all inherited SCPs, RCPs, and declarative policies | Subject to SCPs/RCPs; elevated for delegated services |
| **Immutability** | Cannot be changed once created | Can be created or invited; belongs to 1 org at a time | Designated and revoked by the management account |

#### The Management Account Isolation Principle
Because authorization policies (SCPs and RCPs) do **not** restrict users or roles in the management account:
*   **Zero Workload Anti-Pattern:** The management account must never host application workloads or shared operational services. Workloads in the management account bypass organization-wide permission guardrails and obscure billing allocation.
*   **Delegated Administrators:** Management accounts should offload operational management to designated member accounts:
    1.  *Delegated Admin for Organizations:* Manages and attaches organizational policies (SCPs, RCPs, declarative policies) across roots, OUs, and accounts with fine-grained permissions.
    2.  *Delegated Admin for AWS Services:* Manages organization-integrated services (e.g., Amazon GuardDuty, AWS Security Hub, Amazon Inspector) with full service administration and read-only access to Organizations topology.

---

### 3. Feature Sets: Consolidated Billing vs. All Features

An organization operates under one of two operational modes:

*   **Consolidated Billing:**
    *   Restricted solely to aggregated billing, shared volume discounts, and centralized payment across member accounts.
    *   Lacks advanced governance: cannot apply access control policies (SCPs/RCPs), enforce declarative service baselines, or integrate service-level delegation.
*   **All Features (Recommended Default):**
    *   Encompasses all consolidated billing capabilities alongside centralized governance, security baselines, resource sharing, service control policies, and delegated administration.
    *   *Migration Requirement:* Transitioning an organization from Consolidated Billing to All Features requires formal approval via cryptographic handshakes accepted by all invited member accounts.

---

### 4. Lifecycle: Invitations and Handshakes

Account onboarding into an organization utilizes explicit protocols:

*   **Invitations:** The management account initiates an invitation to a standalone AWS account to join the organization.
*   **Handshakes:** A two-party transactional exchange protocol (sender $\leftrightarrow$ recipient) used behind the scenes and exposed directly via the AWS CLI and API:
    *   `INVITE`: Initiated by the management account asking a standalone account to join the organization.
    *   `ENABLE_ALL_FEATURES`: Dispatched by the management account to all invited member accounts to request upgrade approval from billing-only to full governance.
    *   `APPROVE_ALL_FEATURES`: Returned by member accounts to the management account confirming acceptance of the feature upgrade.

---

### 5. Policy Framework: Authorization vs. Declarative Policies

AWS Organizations separates policy control into two distinct architectural domains: **Authorization Policies** (guardrails restricting access) and **Declarative Policies** (standardizing resource configurations).

```
                             Organization Policies
                                       │
        ┌──────────────────────────────┴──────────────────────────────┐
        ▼                                                             ▼
Authorization Policies                                      Declarative Policies
(Security Guardrails / Maximum Boundaries)                  (Configuration & Lifecycle Standards)
  ├─ Service Control Policies (SCPs)                          ├─ Amazon EC2 Policies
  │   └─ Principal-centric (IAM Users / Roles)                ├─ Backup Policies
  └─ Resource Control Policies (RCPs)                         ├─ Tag Policies
      └─ Resource-centric (S3, KMS, Secrets)                  ├─ AI Services Opt-Out Policies
                                                              ├─ Security Hub & GuardDuty Policies
                                                              ├─ Amazon Bedrock Guardrail Policies
                                                              └─ Upgrade Rollout & S3 Policies
```

#### Authorization Policies: Permission Guardrails

Authorization policies set the absolute ceiling (maximum available permissions) for actions within member accounts. They do not grant permissions; access requires both an explicit IAM allow *and* permission under the authorization guardrail:

*   **Service Control Policies (SCPs) — Principal-Centric:**
    *   Defines maximum allowable permissions for IAM users and IAM roles within member accounts.
    *   Enforces boundaries such as restricting available AWS regions, preventing termination of logging infrastructure, or disabling sensitive API actions across accounts.
    *   *Boundary Scope:* Does **not** apply to the management account.
*   **Resource Control Policies (RCPs) — Resource-Centric:**
    *   Defines maximum allowable permissions directly on resources (e.g., S3 buckets, KMS keys) across member accounts.
    *   Enforces organization data perimeters (e.g., ensuring resources can only be accessed by identities belonging to the organization, or restricting external partner access conditions).
    *   *Boundary Scope:* Does **not** apply to resources within the management account.

#### Declarative Policies: Service Management Baselines

Declarative policies centrally define and enforce configuration requirements across AWS services. Unlike authorization policies, **declarative policies attached to the Root apply to all OUs, member accounts, and the management account itself**:

*   **Amazon EC2 Policies:** Centrally enforces EC2 instance configuration standards and API baselines at scale.
*   **Backup Policies:** Centrally provisions immutable AWS Backup plans and retention schedules across accounts.
*   **Tag Policies:** Standardizes resource tagging schemas, enforcing compliance across cloud assets.
*   **Chat Applications Policies:** Governs account access from collaboration platforms (e.g., Slack, Microsoft Teams).
*   **AI Services Opt-Out Policies:** Centrally mandates data collection and training opt-outs for AWS AI services across all accounts.
*   **Security Hub & GuardDuty Policies:** Centrally activates and standardizes threat detection coverage across all accounts.
*   **Amazon Bedrock Policies:** Automatically applies centralized Bedrock Guardrails across all model inference calls in the organization.
*   **Amazon Inspector Policies:** Centrally enables vulnerability scanning across workloads.
*   **Amazon S3 Policies:** Centrally manages storage configurations and bucket access postures.
*   **AWS Shield Network Security Director Policies:** Enforces DDoS protection and perimeter security baselines.
*   **Upgrade Rollout Policies:** Coordinates and staggers automatic resource and engine upgrades across environments to eliminate simultaneous downtime.

---

## Best Practices Checklist

1.  **Strictly Isolate the Management Account:** Place zero workloads, application services, or operational datastores inside the management account. Keep its credentials strictly secured for organizational maintenance.
2.  **Decouple Admin via Delegated Administrators:** Register dedicated member accounts as delegated admins for security services (GuardDuty, Security Hub, Inspector) and Organizations policy management.
3.  **Implement Dual-Layer Guardrails (SCPs + RCPs):**
    *   Use **SCPs** to restrict principal actions, regions, and critical administrative APIs.
    *   Use **RCPs** to secure the data perimeter, preventing corporate data from leaking outside the organization boundary.
4.  **Structure OUs by Lifecycle and Blast Radius:** Organize accounts under nested OUs (up to 5 levels) based on environment risk (e.g., `Workloads/Production` vs. `Workloads/Pre-Production`) rather than internal corporate org charts.
5.  **Standardize Baselines via Declarative Policies:** Apply tag, backup, AI opt-out, and Bedrock guardrail policies at the root to maintain uniform compliance across every member account and the management account.
