# ⚙️ How It Works – Change Username Pro

**Change Username Pro** allows administrators to securely change any user’s WordPress username from the dashboard — without needing direct database access or custom SQL queries.

---

## 🧠 Internal Workflow

Here’s how the plugin operates behind the scenes when you submit a username change:

### 1. Admin Access Check
- The plugin first checks if the current user has the `manage_options` capability (admin role).
- If not, access to the page and process is denied.

### 2. Display User List
- It fetches a list of all registered users from the WordPress user table.
- A dropdown allows you to select a user to modify.

### 3. Form Submission with Nonce
- A WordPress nonce (`wp_nonce_field`) is used for CSRF protection.
- When the form is submitted, the plugin verifies the nonce token.

### 4. Input Validation
- The new username is checked to ensure:
  - It’s not empty
  - It’s alphanumeric and valid (`sanitize_user`)
  - It doesn’t already exist

### 5. User Update
- If all checks pass, the plugin uses:
  ```php
  wp_update_user([
    'ID' => $user_id,
    'user_login' => $new_username
  ]);
