# File & Folder Structure

Keep files where contributors expect to find them.

## Themes

```
theme/
  style.css            # theme header + master version
  functions.php        # bootstraps the theme; keep it thin
  inc/                 # PHP, split into focused modules
    admin/
    features/
  assets/
    css/
    js/
    images/
  screenshot.png
```

## Plugins

```
plugin/
  plugin-name.php      # main plugin file (header + bootstrap)
  uninstall.php        # clean up options/data on removal
  includes/            # PHP, split into focused modules (or src/)
  assets/
    css/
    js/
    images/
```

## General rules

- **PHP:** keep the entry file thin; put functionality in focused modules under `inc/` (themes) or `includes/` / `src/` (plugins). Don't pile everything into `functions.php`.
- **CSS / JS:** under `assets/css/` and `assets/js/`.
- **Images:** under `assets/images/`.
  - Prefer modern formats - `.svg`, `.webp` - and **optimize before committing**.
  - Avoid large, unoptimized `.jpg` / `.png` files in the repo.
- **Be consistent within a repo.** If a project already uses a layout, match it rather than introducing a second convention.
