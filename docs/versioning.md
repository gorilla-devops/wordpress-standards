# Versioning & File Headers

Every functional file carries a header so anyone can see, at a glance, what it does and which version they're looking at.

## File header

```php
/**
 * File: inc/admin/login-branding.php
 * Version: 1.0.18
 * Description: Adds custom branding to the WordPress login page.
 */
```

Update the `Version` line whenever you change that file (see below).

## Semantic versioning

We follow [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`):

- **MAJOR** - incompatible API changes.
- **MINOR** - backward-compatible new functionality.
- **PATCH** - backward-compatible bug fixes.

Example: `1.0.0` initial release -> `1.1.0` adds a feature -> `1.1.1` fixes a bug.

## Independent file versioning

File versions are **independent of each other**. Each file tracks its own history.

| Principle | Explanation |
|---|---|
| **`style.css` is the theme's master version** | WordPress uses it for theme update detection. Bump it with every release. |
| **Each file has its own version** | A file's version reflects only that file's changes. |
| **Only bump what changed** | Never increment a file's version if it wasn't modified. |
| **Different files, different versions** | It's normal for `style.css`, `functions.php`, and a feature file to all sit at different versions. |

**Rules:**
1. **Do** bump `style.css` with every release (WordPress needs it for theme updates).
2. **Do** bump a file's version when you modify that specific file.
3. **Don't** bump files you didn't change.
4. **Don't** try to synchronise every file's version to `style.css`.

## Update-safety: design for safe updates

Build so that **updating the theme or plugin never wipes a client's customizations**. The principle, not a particular mechanism:

- **Treat core files as overwritable.** Files that ship with the product may be replaced on update. **Never customize them directly** - your changes would be lost.
- **Customize through extension points.** Use WordPress **hooks (actions/filters)**, a child theme, or dedicated customization files that updates don't touch.
- **Make it obvious.** Where useful, note a file's update-safety in its header (e.g. a `Update-Safe:` line) so contributors know which files are safe to edit and which are not.

```php
/**
 * File: inc/admin/theme-settings.php
 * Version: 2.0.0
 * Update-Safe: CORE
 * Description: Settings page. Core file - do not edit directly; it may be overwritten on update.
 *              For customizations, use hooks or a separate file.
 */
```

The goal is simple: **a client can take an update without fear, and a developer always has a safe place to put customizations.**
