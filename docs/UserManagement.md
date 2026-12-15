# User Management

The User Management page is where administrators handle the **lifecycle of users** in CloudPi: inviting them, activating their accounts, adjusting their access, and removing them when they no longer need access. This page focuses on the user lifecycle. For the definitions of each role and what each role can do, see [Role-Based Access Control (RBAC)](rbac.md).

## Accessing User Management

1. Navigate to **Admin Settings → User Management**.
2. The User Management page lists every user you have permission to see.

![User Management page](images/user-management-list.png)

The list shows the following columns:

| Column | Description |
|--------|-------------|
| **User** | Display name and email |
| **Type** | Authentication type — Local or SSO |
| **Role** | The user's CloudPi role, including any custom role |
| **Scope** | Workspace, Project Group, or Project — based on the role |
| **Projects** | Specific projects (or *All Projects* for workspace-scoped users) |
| **Actions** | View, Edit, and Delete icons (visible based on your own role and the target user — see [Editing User Permissions](#editing-user-permissions)) |

!!! note "What you see depends on your role"
    Workspace Administrators see every user in the workspace. Project Administrators only see users with access to their assigned projects, so the list is shorter. The product applies role-based filtering automatically — see [What Each Role Sees](rbac.md#what-each-role-sees) in the RBAC documentation for examples.

A **Status** column, where shown, lists pending users as **Invited** and inactive users as **Deactivated**.

### Search and filter

- Use the **Search Users** field to find a user by name or email
- Use the **All Roles** dropdown to filter by role
- Use the **All Status** dropdown to filter by user status (Active, Pending, Inactive)
- Use the **All Types** dropdown to filter by authentication type (Local or SSO)

## User Lifecycle

A user moves through four stages from invitation to removal:

**Invite** → **Activate** → **Edit** → **Delete**

| # | Stage | Status | What happens |
|---|-------|--------|--------------|
| 1 | **Invite** | Pending | An authorized user clicks **Invite User** and sends an invitation |
| 2 | **Activate** | Active | The user accepts the invitation and can sign in |
| 3 | **Edit** | Active | An authorized user changes the user's projects or project groups (not their role) |
| 4 | **Delete** | Removed | An authorized user removes the user from the workspace |

## Inviting Users

Inviting a user creates a Pending account and sends an invitation email containing a validation link. The user remains Pending until they click the link.

!!! note "Who can invite users"
    You see **Invite User** only if your role has permission to create users. The button is disabled until SMTP is configured under **Admin Settings → Integration → SMTP**.

To invite a user:

1. On the User Management page, click **Invite User** (top-right).
2. Fill in the Invite User dialog:

    | Field | Description |
    |-------|-------------|
    | **Email Address** *(required)* | The user's email address |
    | **Display Name** *(optional)* | A friendly name for the user |
    | **User Type** *(required)* | **Local User** signs in with email and password. SSO options, named **<Provider> (SSO)**, sign in through your identity provider. Until [SSO](SSOSetup.md) is configured, a disabled **SSO User** option is shown |
    | **Role** *(required)* | A predefined role or one of your custom roles. Each predefined role shows its scope. See [Role-Based Access Control](rbac.md) |

3. After you pick a role, choose what it applies to:

    | Scope | Predefined roles | Selection |
    |-------|------------------|-----------|
    | **Workspace** | Workspace Admin | None. The role covers the whole workspace |
    | **Project Group** | Workspace User | **Select Project Groups**: click each group to select it |
    | **Project** | Project Admin, Project User | **Select Projects**: click each project to select it |

4. Click **Send Invitation**.

![Invite User dialog](images/user-management-invite.png)

You can change a user's project group or project assignments later from the [Edit](#editing-user-permissions) action — the role itself cannot be changed without re-inviting.

### Activation (the user's side)

The invited user receives an email with a validation link. After they use the link, their status changes from **Pending** to **Active** and they can sign in.

## Viewing a User's Details

Click a user's row, or the **View Details & Permissions** icon (eye), to open the **User Details & Permissions** dialog. It shows the user's role, status, and projects, plus **Menu Permissions**: the access level (**FULL**, **WRITE**, **READ**, or **NONE**) for each menu.

![View user permissions](images/user-management-view-permissions.png)

The View action is available to anyone who can see the user in the list. It does not modify anything — use it to confirm a user's current access before deciding whether to edit or remove them.

## Editing User Permissions

You can change which project groups or projects a user has access to *without* deleting and re-inviting them.

!!! warning "Roles cannot be changed by editing"
    The Edit form does **not** allow changing a user's role. Email and Role are shown as **read-only**. To change a user's role, remove the user and re-invite them with the new role. See [Changing a User's Role](#changing-a-users-role) below.

### Who can edit whom

| Target user's role | Who can edit |
|--------------------|--------------|
| CloudPi Administrator | Nobody |
| Workspace Admin, or any other workspace-scoped role | Nobody |
| Workspace User | CloudPi Administrator, Workspace Admin |
| Project Admin, Project User | CloudPi Administrator, Workspace Admin, Workspace User |

The Edit icon (pencil) also requires permission to update users, and appears only for **Active** users.

### How to edit

1. Click the **Edit User** icon (pencil) in the user's row. The **Edit User** dialog opens.
2. Name, email, role, and status are read-only.
3. Click project groups (Workspace User) or projects (Project Admin and Project User) to add or remove them.
4. Click **Save Changes**, or **Cancel** to discard.

!!! note "At least one assignment is required"
    A user must keep at least one project group or project.

![Edit user dialog](images/user-management-edit.png)

## Authentication Types

CloudPi supports two authentication methods. The type is set at invitation time and determines how the user signs in.

| Type | Sign-in flow |
|------|--------------|
| **Local User** | Authenticates with email and password. Receives a verification email at invitation time and sets their password before first sign-in |
| **SSO User** | Authenticates through your organization's identity provider (e.g., Okta, Azure AD, Google Workspace). Requires SSO to be configured for your workspace — see [SSO Setup](SSOSetup.md) |

## User Status

| Status | Meaning |
|--------|---------|
| **Active** | The user has accepted the invitation and can use CloudPi |
| **Pending** | The user has been invited but has not yet accepted |
| **Inactive** | The user's account is not active |

## Deleting Users

!!! warning "What deleting does"
    Deleting removes the user's roles and permissions in this workspace, and they show as **Deactivated**. If they belong to no other workspace, their CloudPi account is closed. Their tasks are kept.

1. In the user's row, click the **Delete User** icon (trash).
2. Check the role and projects listed in the dialog.
3. Click **Delete User**.

![Delete User dialog](images/user-management-delete.png)

To give the person access again, send a new invitation.

### Who can delete whom

| Target user's role | Who can delete |
|--------------------|----------------|
| CloudPi Administrator | Nobody |
| Workspace Admin, Workspace User | CloudPi Administrator, Workspace Admin |
| Project Admin | CloudPi Administrator, Workspace Admin, Workspace User |
| Project User | CloudPi Administrator, Workspace Admin, Workspace User, Project Admin |

A Project Admin can delete a Project User only when they share a project. Your role also needs permission to delete users. For custom roles, you need the same or a higher scope.

## Changing a User's Role

CloudPi does not support changing a user's role on an existing account. To move a user from one role to another:

1. **Delete** the user. This removes their access to the workspace.
2. **Re-invite** the user from **Invite User** with the new role and the appropriate scope.

## Best Practices

- **Plan invitations in advance.** Decide on the role and scope before sending an invitation rather than inviting first and editing afterwards.
- **Prefer project-scoped invitations** for users who only need access to specific projects. They are clearer and align with the principle of least privilege.
- **Review pending invitations weekly.** If an invitation has been Pending for more than a few days, check that the user received the email.
- **Audit user access quarterly.** Filter the user list by role and confirm each user still needs the access they have. Delete users who have left the team.
- **Use Edit Permissions for routine changes.** It is faster than deleting and re-inviting, and it keeps the user's records.
- **Use delete and re-invite only for role changes.** That is the only path to change a user's role.
- **Document SSO mappings.** If you use SSO, keep a record of which identity provider users belong to and how their groups map to CloudPi roles.

## Related Documentation

- [Role-Based Access Control (RBAC)](rbac.md) — what each role can do and how access is scoped
- [SSO Setup](SSOSetup.md) — configure Single Sign-On for your workspace
- [Service Accounts](ServiceAccounts.md) — for non-human (API / automation) access to CloudPi
