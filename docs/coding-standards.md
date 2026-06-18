# Coding Standards & Security

Follow the official [WordPress Coding Standards](https://developer.wordpress.org/coding-standards/) for PHP, JavaScript, and CSS, plus the security and performance rules below.

## PHP

- Run `phpcs --standard=WordPress` on all PHP before opening a pull request:
  ```bash
  phpcs --standard=WordPress path/to/your/code
  ```
- **Guard every PHP file against direct access.** Every `.php` file (themes, plugins, `inc/` includes, templates) must bail out at the top if WordPress is not loaded, so the file cannot be executed directly by hitting its URL. Use this exact multi-line form (WordPress-spaced, single quotes):
  ```php
  // Exit if accessed directly.
  if ( ! defined( 'ABSPATH' ) ) {
      exit;
  }
  ```
  This applies even to files that only declare a class or functions. Do not use the condensed one-liner `if ( ! defined( 'ABSPATH' ) ) { exit; }`.
- **Escape all output:** `esc_html()`, `esc_attr()`, `esc_url()`, `wp_kses_post()`, etc.
- **Sanitize and validate all input:** `sanitize_text_field()`, `absint()`, `intval()`, etc.
- **Use nonces and capability checks** for every form, AJAX handler, and settings action.
- **Make all user-facing strings translatable:** `__()`, `_e()`, `esc_html__()`, with a consistent text domain.
- **Use hooks/filters for extensibility** instead of editing core files.

## JavaScript

- Follow the [WordPress JavaScript Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/javascript/).
- Sanitize/escape any dynamic content from PHP or AJAX before inserting it into the DOM.

## CSS

- Follow the [WordPress CSS Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/css/).
- Prefer class-based selectors; avoid inline styles.

## Accessibility

Accessibility is part of the WordPress coding standards, not an extra. Target [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/) **2.2 Level AA**:

- Use **semantic HTML** (headings in order, `<button>` for buttons, `<label>` for inputs) and add **alt text** for meaningful images.
- Ensure keyboard operability and a visible focus state; don't rely on colour alone to convey meaning.
- **Validate markup** with the [W3C HTML validator](https://validator.w3.org/), and follow the [WordPress Accessibility Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/accessibility/).

## Settings & admin pages

- Register settings with the [Settings API](https://developer.wordpress.org/plugins/settings/settings-api/) and sanitize on save.
- Restrict admin menus/pages to the appropriate capability (e.g. `manage_options`).
- Don't hijack the top-level admin menu for a small tool - place it under an existing menu (e.g. **Tools**) unless it genuinely warrants its own.

## Security checklist

- **Guard every PHP file** with the `ABSPATH` check (see PHP above) so no file can be executed directly.
- **Never trust user input** - sanitize, validate, and escape, every time.
- Use [nonces](https://developer.wordpress.org/plugins/security/nonces/) for all forms and AJAX endpoints.
- Perform **capability checks** before any sensitive operation.
- Provide a complete `uninstall.php` (plugins) to clean up options and data on removal.

## Performance: load assets only where they're used

This is one of the highest-impact things you can do for page speed, and most developers skip it. **Every stylesheet and script should load only on the pages that actually use it** - not site-wide.

- **Always enqueue** via `wp_enqueue_style()` / `wp_enqueue_script()` on the `wp_enqueue_scripts` hook, with dependencies and a version. Never hard-code `<link>`/`<script>` tags, and never use CSS `@import`.
- **Wrap each enqueue in a condition** so the asset ships only where needed:
  ```php
  add_action( 'wp_enqueue_scripts', 'gd_conditional_assets' );
  function gd_conditional_assets() {
      // Homepage only.
      if ( is_front_page() ) {
          wp_enqueue_style( 'gd-home', get_stylesheet_directory_uri() . '/assets/css/home.css', array(), '1.0.0' );
      }
      // A specific page only.
      if ( is_page( 'contact' ) ) {
          wp_enqueue_script( 'gd-contact', get_stylesheet_directory_uri() . '/assets/js/contact.js', array(), '1.0.0', true );
      }
  }
  ```
- **Even better, load on demand** - only if the content actually uses the feature:
  ```php
  if ( is_singular() && has_block( 'core/gallery' ) ) {
      wp_enqueue_style( 'gd-gallery', get_stylesheet_directory_uri() . '/assets/css/gallery.css', array(), '1.0.0' );
  }
  ```
- **Dequeue assets that load site-wide unnecessarily** (often from third-party plugins), keeping them only where used. Run at a later priority so it fires after the asset is registered:
  ```php
  add_action( 'wp_enqueue_scripts', 'gd_dequeue_unused', 100 );
  function gd_dequeue_unused() {
      if ( ! is_page( 'contact' ) ) {
          wp_dequeue_style( 'some-plugin-style' );
          wp_dequeue_script( 'some-plugin-script' );
      }
  }
  ```
- **Load JavaScript in the footer** (`true` as the last `wp_enqueue_script` argument) unless it must run earlier, and **version every asset** for cache-busting.

The result is fewer requests and less render-blocking CSS/JS on every page - directly improving Core Web Vitals.

## References

- [WordPress Coding Standards](https://developer.wordpress.org/coding-standards/)
- [Plugin Developer Handbook](https://developer.wordpress.org/plugins/)
- [Security Best Practices](https://developer.wordpress.org/plugins/security/)
- [Settings API](https://developer.wordpress.org/plugins/settings/settings-api/)
- [Data Validation & Sanitization](https://developer.wordpress.org/plugins/security/securing-input/)
- [Nonces](https://developer.wordpress.org/plugins/security/nonces/)
- [Conditional Tags](https://developer.wordpress.org/themes/basics/conditional-tags/)
