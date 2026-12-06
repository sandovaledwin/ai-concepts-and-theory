# Google Cloud Resource Hierarchy
*[[Based on Google Cloud](references/raw-google-cloud-resource-hierarchy)]*

## Introduction

Managing cloud infrastructure across an enterprise requires balancing centralized governance with team autonomy. Without a structured boundary model, cloud assets risk being tied to personal employee accounts, resulting in orphan projects, security blind spots, and fragmented billing. The Google Cloud resource hierarchy addresses this by providing a two-way binding: a strict parent-child structure for centralized asset ownership and an inheritance tree for access control and organization policies.

At its core, the Google Cloud resource hierarchy consists of four structural tiers: **Organization**, **Folders**, **Projects**, and **Service Resources**. All resources beneath the root organization have exactly one immediate parent. This directed tree structure governs the lifecycle of cloud assets—ensuring resources belong to the enterprise rather than individual creators—while establishing precise attachment points where Identity and Access Management (IAM) and organization policies cascade downward.

---

## Main Points

### 1. Hierarchical Structural Topology

Google Cloud models resource management as a strict directed tree where policies and lifecycle dependencies flow downward from the organization root to leaf service resources:

```
                  ┌──────────────────────────────────────────────┐
                  │ Google Workspace / Cloud Identity Customer   │
                  └──────────────────────┬───────────────────────┘
                                         │ (1:1 Domain Binding)
                                         ▼
                  ┌──────────────────────────────────────────────┐
                  │              Organization (Root)             │
                  │             organizations/123456789          │
                  └──────────────────────┬───────────────────────┘
                                         │
                 ┌───────────────────────┴───────────────────────┐
                 ▼                                               ▼
       ┌──────────────────┐                            ┌──────────────────┐
       │  Core IT Folder  │                            │ Business Unit OU │
       │  folders/100001  │                            │  folders/100002  │
       └─────────┬────────┘                            └─────────┬────────┘
                 │                                               │
                 ▼                                     ┌─────────┴─────────┐
       ┌──────────────────┐                            ▼                   ▼
       │ Shared Net Proj  │                  ┌──────────────────┐ ┌──────────────────┐
       │   projects/net   │                  │ Prod Env Folder  │ │ Dev Env Folder   │
       └─────────┬────────┘                  │  folders/200001  │ │  folders/200002  │
                 │                           └─────────┬────────┘ └─────────┬────────┘
                 ▼                                     │                   │
        ┌─────────────────┐                            ▼                   ▼
        │ Cloud DNS, VPCs │                  ┌──────────────────┐ ┌──────────────────┐
        └─────────────────┘                  │ App-Prod Project │ │ App-Dev Project  │
                                             │   projects/p-99  │ │   projects/d-01  │
                                             └─────────┬────────┘ └─────────┬────────┘
                                                       │                   │
                                                       ▼                   ▼
                                              ┌─────────────────┐ ┌─────────────────┐
                                              │ GCE, GCS, BigQ  │ │ GCE, GCS, Spanner│
                                              └─────────────────┘ └─────────────────┘
```

The hierarchy operates under two foundational architectural principles:
*   **Centralized Asset Ownership:** The lifecycle of every resource is bound to its parent. Projects belong to the organization rather than the engineer who provisioned them. If an employee leaves the company, projects, data, and configurations remain intact and accessible to administrators.
*   **Hierarchical Policy Inheritance:** Organizational policies, IAM allow policies, and IAM deny policies attach to container nodes (organization, folders, projects) and are inherited by all subordinate child resources, eliminating repetitive per-resource permission management.

---

### 2. The Organization Resource (Root Node)

The organization resource (`organizations/{org_id}`) represents the enterprise and acts as the root node of the entire hierarchy. It provides centralized visibility and supervisory control over every project and folder across the company.

#### Identity Domain Association
*   **1:1 Customer Binding:** An organization resource is tied strictly to exactly one **Google Workspace** or **Cloud Identity** account domain.
*   **Automatic Provisioning:** When a user belonging to a verified Google Workspace or Cloud Identity domain creates their first Google Cloud project, an organization resource is automatically provisioned for that domain.
*   **Separation of Duties:**
    *   *Google Workspace / Cloud Identity Super Admin:* Verifies domain ownership, acts as account recovery contact, and holds default rights to assign IAM roles. Their primary responsibility in Google Cloud is bootstrapping the environment by assigning the **Organization Administrator** (`roles/resourcemanager.organizationAdmin`) role.
    *   *Organization Administrator:* Manages Google Cloud resource hierarchy, assigns org-level roles, configures organization policies, and oversees projects without needing Google Workspace super admin privileges.
*   **Managed User Constraints:** Once an organization exists, domain users are strictly constrained: they cannot create standalone, unmanaged projects outside the organization. New projects automatically default to belonging to their home organization.

#### Resource Attributes & Structure
An organization resource is identified by a unique numeric ID, display name (derived from the primary domain), and the immutable directory customer ID:

```json
{
  "name": "organizations/34739118321",
  "displayName": "example-corp.com",
  "owner": {
    "directoryCustomerId": "C012ba234"
  },
  "lifecycleState": "ACTIVE",
  "creationTime": "2020-01-07T21:59:43.314Z"
}
```

*Initial Allow Policy:* A newly created organization automatically grants the `Project Creator` (`roles/resourcemanager.projectCreator`) and `Billing Account Creator` (`roles/billing.creator`) roles to the entire Google Workspace/Cloud Identity domain, ensuring existing developer workflows remain uninterrupted while governance is phased in.

---

### 3. The Folder Resource (Sub-Organizations & Delegation)

Folder resources (`folders/{folder_id}`) provide an optional grouping layer between the organization root and child projects. Folders act as virtual sub-organizations, establishing administrative and security isolation boundaries.

*   **Prerequisite:** Requires an active organization resource.
*   **Nesting & Modeling:** Folders can contain projects and nested child folders, allowing enterprises to model complex operating structures:
    *   *Legal Entities & Subsidiaries:* Top-level folders for regional corporate entities.
    *   *Business Departments:* Mid-level folders for Engineering, Marketing, Finance.
    *   *Lifecycle Environments:* Sub-level folders for `Production`, `Staging`, and `Development`.
    *   *Application Boundaries:* Granular folders dedicated to specific product architectures.
*   **Administrative Delegation:** Administrative roles can be scoped strictly to a folder. For instance, granting a department head the `Folder Admin` role allows them to manage projects and access within their team's container without granting permissions across the broader enterprise.
*   **Access Scoping:** Departmental engineers can be granted access restricted strictly to their assigned folder, preventing unauthorized cross-department resource creation or inspection.

```json
{
  "name": "folders/634792535758",
  "displayName": "Engineering-Prod",
  "parent": "organizations/34739118321",
  "lifecycleState": "ACTIVE",
  "createTime": "2025-01-07T21:59:43.314Z"
}
```

---

### 4. The Project Resource (Fundamental Operational Primitive)

The project resource (`projects/{project_id}`) is the base organizing entity required to interact with Google Cloud. All cloud service resources (Compute Engine instances, Cloud Storage buckets, BigQuery datasets) must live within a single project.

#### Core Project Identifiers
Every project possesses three distinct identifiers that govern API interaction, configuration, and UI navigation:

| Identifier | Format | Mutability | Uniqueness Scope | Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Project ID** | User-chosen string (e.g., `prod-analytics-app-01`) | Immutable after creation | **Globally unique** across all of Google Cloud | Required for CLI, API requests, code configurations |
| **Project Number** | Google-assigned 12-digit integer (e.g., `464036093014`) | Immutable (read-only) | **Globally unique** across all of Google Cloud | Internal tracking, service agents, IAM binding references |
| **Project Name** | User-friendly display string (e.g., `Prod Analytics`) | **Mutable** anytime | Non-unique (user-defined) | Console display and visual identification |

#### Project Attributes
*   **Lifecycle State:** Tracks operational availability (e.g., `ACTIVE`, `DELETE_REQUESTED`).
*   **Labels:** Key-value pairs used for organizational metadata, querying, filtering, and billing export categorization.
*   **Initial Permissions:** The account that creates a project is automatically granted the `Owner` (`roles/owner`) role on that project.

```json
{
  "name": "my-project",
  "projectId": "analytics-prod-994",
  "projectNumber": "464036093014",
  "parent": {
    "type": "folder",
    "id": "634792535758"
  },
  "labels": {
    "environment": "production",
    "cost-center": "data-platform"
  },
  "lifecycleState": "ACTIVE",
  "createTime": "2020-01-07T21:59:43.314Z"
}
```

#### Standalone vs. Managed Projects
*   *Free Tier / Trial Users:* Can create standalone projects that act as the root of their own individual hierarchies without an organization resource.
*   *Enterprise Migration:* Standalone projects created prior to organization setup (or outside domain identity) can be migrated under the organization root or folders using Resource Manager migration tools.

---

### 5. Policy Inheritance and Governance Mechanics

Governance across the Google Cloud resource hierarchy flows strictly from top to bottom. The effective security and operational configuration of any resource is the aggregate result of policies applied directly to that resource plus all policies inherited from ancestor nodes:

```
                  ┌──────────────────────────────┐
                  │  Organization Allow/Deny     │
                  └──────────────┬───────────────┘
                                 │
                                 ▼ (Inherited)
                  ┌──────────────────────────────┐
                  │     Folder Allow/Deny        │
                  └──────────────┬───────────────┘
                                 │
                                 ▼ (Inherited)
                  ┌──────────────────────────────┐
                  │     Project Allow/Deny       │
                  └──────────────┬───────────────┘
                                 │
                                 ▼ (Effective Policy)
                  ┌──────────────────────────────┐
                  │   Target Service Resource    │
                  └──────────────────────────────┘
```

1.  **IAM Allow Policies:** Granting a role at an upper level (e.g., granting `Network Admin` at the Organization or Infrastructure Folder level) gives the identity that role across *all* descendant folders and projects. Permissions cannot be stripped or revoked at a lower level if they were granted at an upper level.
2.  **IAM Deny Policies:** Deny policies evaluated down the tree take precedence over allow policies. If an organization-level deny policy restricts an action, no child folder or project allow policy can override it.
3.  **Organization Policies:** Centrally configured guardrails that restrict resource configurations (e.g., enforcing uniform bucket-level access, disabling external IP creation, restricting allowed service APIs). Policies set at the organization or folder level cascade to all child projects unless explicit inheritance rules or overrides are specified.

---

### 6. Resource Hierarchy Tier Comparison

| Dimension | Organization | Folder | Project | Service Resource |
| :--- | :--- | :--- | :--- | :--- |
| **Hierarchical Position** | Root node (Top) | Intermediate node | Child container | Leaf node |
| **Cardinality** | 1 per domain account | 0 to many (nested) | 1 to many per folder/org | Many per project |
| **Primary Function** | Enterprise ownership & global guardrails | Environment/team isolation & delegated administration | Service enablement, API management & billing anchor | Actual compute, storage, or database workloads |
| **Prerequisites** | Google Workspace or Cloud Identity | Organization resource | Organization (or standalone for free tier) | Active Project & enabled APIs |
| **Key Roles** | `Organization Admin` | `Folder Admin`, `Folder Viewer` | `Project Owner`, `Project Editor`, `Project Viewer` | Service-specific roles (e.g., `Storage Object Admin`) |

---

## Best Practices Checklist

1.  **Anchor Root in Cloud Identity / Google Workspace:** Bootstrap the organization resource under a verified corporate domain. Establish separation of duties by keeping Workspace Super Admin duties distinct from GCP Organization Administrator roles.
2.  **Structure Folders by Environment and Workload, Not Org Charts:** Avoid structuring folders strictly around transient corporate hierarchies. Instead, structure top-level folders by business unit or compliance boundary, and nested folders by environment lifecycle (`Prod`, `Stage`, `Dev`) to align with security boundaries.
3.  **Leverage High-Level Role Inheritance for Core Platform Teams:** Grant cross-cutting roles (such as `Network Admin` or `Security Reviewer`) at the organization or top-level infrastructure folder level to eliminate the operational overhead of granting permissions project by project.
4.  **Eliminate Shadow Projects via Managed Project Rules:** Ensure all developer accounts operate within the managed domain so that projects are automatically bound to the organization, preventing orphaned assets when engineers depart.
5.  **Use Descriptive, Immutable Project IDs:** Choose clear, standardized naming conventions for `projectId` (e.g., `[dept]-[app]-[env]`) early, recognizing that project IDs cannot be changed once provisioned.
6.  **Migrate Legacy Standalone Projects:** Systematically discover and migrate pre-existing standalone projects into the organization hierarchy to enforce unified billing, audit logging, and organization policy guardrails.
