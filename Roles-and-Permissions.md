## Terminology

1. **Abilities** – Fine-grained permissions that control access to specific actions or features. Abilities can be assigned directly to users or through roles.
2. **Roles** – A collection of abilities grouped together to simplify permission management. Roles can be assigned to users to grant them multiple abilities at once.

## Accessing the Superuser Account

When seeding the database, a default **superadmin** account is created with the following credentials:

```
Email:    admin@example.com  
Password: password
```

This account has full access to all administrative features in the system, allowing you to manage users, roles, and content across the wiki.

### Changing the Admin User

If you'd like to replace the default admin user:

1. **Option 1**: Update the existing user's email and password from the settings panel.
2. **Option 2**:

   * Create a new user account.
   * Assign the **superuser** role or the required abilities to the new account.
   * Log in with the new account and delete the original default user, if desired.

> ⚠️ **Important:** Always ensure at least one user retains superuser or equivalent permissions to avoid being locked out of administrative access.
## Admin Panel and Global Permissions

OnixWiki uses a role-based access control system built around **abilities** and **roles**. You can manage permissions via the **admin panel**, accessible by clicking **"Admin"** in the user dropdown menu (only visible if you have the appropriate ability).

### Admin Panel Overview

* **Users Panel**:

  * View and manage all users
  * Assign or remove roles
  * Delete users if necessary

* **Roles Panel**:

  * View and manage roles
  * Enable or disable specific abilities for each role

This system offers a flexible and secure way to control who can access and perform actions throughout the wiki.

---

## Page-Specific Ability Overrides

In addition to global permissions, OnixWiki supports **page-level ability overrides**. This allows finer control over specific pages. For example, you may want to prevent writers from editing the "Home" page even if their role normally allows it.

To configure overrides (assuming you have permission to do so):

1. Open the **Abilities** tab for the specific page.
2. You'll see a table of existing overrides and a button or popover to add new ones.
3. When adding an override:

   * Choose an **ability type** (e.g., View, Update, Edit Page Abilities, Delete).
   * Select a **target** (user or role).
   * Set the rule to **forbidden** or **allowed**.

> **Important:**
>
> * **Forbidden** overrides take precedence over allowed abilities.
> * If "forbidden" is off, the override behaves like an "allow".
> * This mechanism lets you restrict actions even if the user has global permissions.

### View Restrictions

By default, all pages are publicly viewable. If you'd like to restrict view access to authenticated users or specific roles, you can enable **Restricted Mode** in the page's Abilities menu. When enabled, the **View** ability must be granted explicitly for users to access the page.