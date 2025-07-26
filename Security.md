# Plugin Security

We take WordPress security seriously. Here’s how **Change Username Pro** keeps your site safe:

---

## 🔐 Key Security Features

- **Nonce Verification:** Every form submission is validated with a WordPress nonce to prevent CSRF attacks.
- **Capability Check:** Only users with the `manage_options` capability (Admins) can access the Change Username page.
- **Input Sanitization:** All inputs are sanitized using `sanitize_user()` and validated for uniqueness.
- **No Direct SQL Queries:** Usernames are updated using WordPress’s native user management functions.
- **Error Handling:** Validation prevents conflicts or accidental overwrites of existing usernames.

---

## 🧪 Tips

- Always keep your WordPress core, themes, and plugins updated.
- Use a strong password and two-factor authentication for admin accounts.
