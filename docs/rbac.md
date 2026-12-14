# Role-Based Access Control (RBAC)

CloudPi uses role-based access control (RBAC) to determine what each user can see and do. CloudPi has predefined **system** roles and lets you create **custom** roles. Access is also scoped by **workspace**, **project group**, and **project**, so two users with the same role can see different data depending on what they have been assigned.

This page describes the CloudPi roles, what each role can do, how access is scoped, and how to manage user roles in the product.

## Roles

| Role | Type | Scope |
|------|------|-------|
| **CloudPi Administrator** | System | Platform-wide (configuration only, no access to customer data) |
| **Workspace Admin** | System | Workspace |
| **Workspace User** | System | Project Group |
| **Project Admin** | System | Project |
| **Project User** | System | Project |
| Roles you create, such as **Viewer** | Custom | Chosen when the role is created |

### CloudPi Administrator

CloudPi Administrators are platform operators (CloudPi staff) responsible for provisioning workspaces, managing platform-level users, and configuring system-wide settings.

**Important — CloudPi Administrators do NOT have access to customer data.** Authorization rules explicitly block this role from billing, cost, project, budget, credential, report, and recommendation data. This separation is enforced at the authorization service level so that platform operations and customer data remain segregated.

**Key capabilities:**

- Provision and configure workspaces
- Manage platform-level users
- Access system configuration and platform-wide admin settings

**Cannot:**

- View any customer billing, cost, or budget data
- Access customer projects, recommendations, or credentials

**Typical users:** CloudPi platform engineers and support staff (not customer team members).

### Workspace Admin

The highest customer-facing role, with **FULL** access to every menu across the whole workspace, including all Admin Settings.

**Typical users:** Cloud platform managers, FinOps leads.

### Workspace User

Has **FULL** access to the working menus (Dashboard, Cost Assignment, Analysis, Financials, Automation, and so on) for the assigned project groups. In Admin Settings it can manage users with a lower scope (**WRITE** on User Management) and can only read Roles & Permissions, Integration, Billing & Subscription, Policy Settings, and Service Accounts.

**Typical users:** Team leads and department managers.

### Project Admin

Has **FULL** access to the working menus for the assigned projects. Admin Settings is limited to User Management, Roles & Permissions (read only), and Activity Logs.

**Typical users:** Cloud architects and project managers.

### Project User

Has **READ** access to the working menus for the assigned projects. It has no Admin Settings.

**Typical users:** Developers, analysts, and stakeholders who need cost visibility.

### Custom roles

A custom role has its own scope and a permission level for each menu. Users see only the menus with **Read** access or above. A workspace may include a custom role named **Viewer**; check its permissions before assigning it, because a role with no menu permissions sees no menus.

## Menu Permissions by System Role

| Menu | Workspace Admin | Workspace User | Project Admin | Project User |
|------|:----:|:----:|:----:|:----:|
| Home, Dashboard, Cost Assignment, Analysis, Financials, Recommendation, Tag Governance, Automation, Tasks & Tickets | FULL | FULL | FULL | READ |
| User Management | FULL | WRITE | FULL | — |
| Roles & Permissions | FULL | READ | READ | — |
| Integration, Billing & Subscription, Policy Settings, Service Accounts | FULL | READ | — | — |
| Activity Logs | FULL | FULL | FULL | — |

Menu permissions are only one part of the check. Which users you can edit or delete also depends on their role; see [User Management](UserManagement.md#who-can-edit-whom).

## How Access Is Scoped

Roles only describe *what* a user can do; their **scope** describes *where* they can do it. Scope is layered:

| Scope Level | Set when… | Effect |
|-------------|-----------|--------|
| **Workspace** | Workspace Admin is assigned during invitation | Full access to everything in the workspace |
| **Project Group** | Workspace User is assigned to specific project groups | Access limited to projects inside those groups |
| **Project** | Project Admin or Project User is assigned to specific projects | Access limited to those individual projects |

Two users with the same role can therefore see different data — for example, two Project Admins can be scoped to different projects, and each will only see their own.

## What Each Role Sees

CloudPi filters the navigation menu, the landing page tiles, and the User Management list according to the signed-in user's role. The screenshots in this section show the differences between system roles.

### Landing page — CloudPi Administrator

CloudPi Administrators see only the **Onboarding** and **Admin Settings** tiles. There is no Home Page or My Reports tile because this role has no access to customer billing or cost data.

![Landing page as CloudPi Administrator](images/rbac-landing-cp-admin.png)

### Landing page — Workspace Admin

Workspace Admins see Home Page, My Reports, Onboarding, Cost Assignment, Billing Analysis, and Admin Settings.

![Landing page as Workspace Admin](images/rbac-landing-ws-admin.png)

### Landing page — Workspace User

Workspace Users see the same tiles as Workspace Admins. The difference is in *what* each tile reveals: only the assigned project groups, with mostly read-only Admin Settings.

![Landing page as Workspace User](images/rbac-landing-ws-user.png)

### Landing page — Project Admin

Project Admins see fewer tiles — Onboarding is hidden because they are not responsible for connecting cloud accounts. They see Home Page, My Reports, Cost Assignment, Billing Analysis, and Admin Settings.

![Landing page as Project Administrator](images/rbac-landing-proj-admin.png)

!!! note "Project User landing page"
    Project Users see Home Page, My Reports, Projects, and Billing Analysis. There is no Admin Settings tile.

### User Management visibility differs by role

User Management itself is filtered by role. A Workspace Admin sees every user in the workspace. A Project Admin sees the list filtered to their projects, marked **Results are filtered to your projects**.

**Workspace Admin view of User Management** — all users in the workspace are visible:

![User Management as Workspace Admin](images/rbac-user-management-ws-admin.png)

**Project Admin view of User Management** — only users with access to the Project Admin's assigned projects are visible:

![User Management as Project Admin](images/rbac-user-management-proj-admin.png)

The Workspace User in the first screenshot does not appear in the Project Admin's view.

## Managing Roles and Permissions

To view roles and permissions:

1. Navigate to **Admin Settings → Roles & Permissions**. Workspace Admins can manage roles; Workspace Users and Project Admins can only view them.
2. The Roles & Permissions page lists the system and custom roles.

![Roles & Permissions page in Admin Settings](images/rbac-roles-permissions.png)

The page shows each role with:

- **Role Name** — the display name of the role
- **Type** — System (predefined, read-only) or Custom (created by your workspace, editable)
- **Scope** — Workspace, Project Group, or Project — determines what the role can be applied to
- **Menus** — the count of menus this role has access to (e.g., *39 menus*)
- **Actions** — view details, edit, or delete (Custom roles only)

System roles are predefined and cannot be edited or removed. To change what a user can do, change their role assignment or their project / project group scope rather than editing the role itself. Create a custom role with **Create Role**: enter a **Role Name**, choose a **Role Scope**, and set the **Menu Permissions**. Edit or delete it from its row.

### Viewing a Role's Permissions

Click the **View** icon (eye) on any role row to open the role detail panel. The panel shows the role's display name, scope, and the complete list of menus the role has access to. Use this to confirm what a role can see before assigning it to a user.

**Workspace Admin role detail:**

![View — Workspace Admin role permissions](images/rbac-view-workspace-admin.png)

**Workspace User role detail:**

![View — Workspace User role permissions](images/rbac-view-workspace-user.png)

The same View action is available for every role on the Roles & Permissions page. Permissions are presented in the same format regardless of which role you select.

## Role Delegation

When inviting a user, the role being granted cannot be more privileged than the inviter's own role. For example, a Workspace User cannot invite a Workspace Admin. An existing user's role cannot be changed; see [Changing a User's Role](UserManagement.md#changing-a-users-role).

If you attempt this, the system rejects the request with a privilege escalation error and records the event in the audit log.

## Best Practices

- **Use the least-privileged role** that lets a user do their job. Start with Project User or a read-only custom role, and elevate only when needed.
- **Assign Workspace Admin sparingly.** This role can affect every project in the workspace, including deletion.
- **Use project group scoping for Workspace Users.** Group projects by team or business unit so a single role assignment grants access to a logical bundle.
- **Use a read-only custom role for auditors** who need wider visibility than Project User.
- **Review user assignments regularly** — at least quarterly — to make sure scope still matches each user's responsibilities.
- **Remember CloudPi Administrators cannot see your data.** This is by design and helps satisfy data segregation requirements for compliance.
