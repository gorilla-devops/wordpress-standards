# Code Style

Consistent, readable code that any contributor can navigate.

## Table of contents for larger files

For larger `.php` or `.css` files, add a Table of Contents at the top so contributors can navigate quickly.

- **Use a TOC** for files over **~150 lines** or with **multiple sections**.
- **Skip it** for short, single-purpose files.
- Number the sections, and match each TOC entry to an in-file section header.

**PHP:**
```php
/**
 * Table of Contents
 * 1. Initialization Functions
 * 2. Custom Hooks and Filters
 * 3. Helper Functions
 * 4. AJAX Handlers
 */
```

**CSS:**
```css
/* ============================================
 * Table of Contents
 * ============================================
 * 1. General Styles
 * 2. Header Styles
 * 3. Footer Styles
 * 4. Component-Specific Styles
 */
```

Keep the TOC in sync when you add, remove, or restructure sections.

## Section headers

Every section header follows the same structure: a numbered title matching the TOC, a blank line, then a PHPDoc-style description.

```php
/* 5.1 Copyright Function */

/**
 * Overwrite the default copyright text.
 */
function gd_custom_copyright() {
    // ...
}
```

Avoid: missing description, missing blank line, or cramming the description onto the title line.

## Function comments (PHPDoc)

```php
/**
 * Short description of the function.
 *
 * Longer description if needed, explaining what it does,
 * its parameters, and its return value.
 *
 * @param string $param_name Description of the parameter.
 * @return void
 */
function gd_custom_function( $param_name ) {
    // ...
}
```

## Configuration variable alignment

Align inline comments on grouped configuration variables for readability. Use the longest variable name in the group to set the column.

```php
// Aligned:
$enable_variable_name           = false;   // Comment description here
$enable_very_long_variable_name = true;    // Comment description here

// Not this:
$enable_variable_name = false; // Comment here
$enable_long_variable_name = true;   // Different spacing
```

## wp-config.php: key constants

All licence keys, API keys and tokens go in **one block**, directly above the
`/* That's all, stop editing! */` line. Never scatter them through the file.

- One docblock header: `License key constants`.
- One short `//` label per key: the plugin or service name only. No sentences, ticket numbers or dates.
- A blank line after each key. Keys that belong together (a site key and its secret) stay together.
- WordPress spacing: `define( 'NAME', 'value' );`.
- A block a plugin writes itself keeps its own markers and spacing (e.g. Really Simple Security's
  `//Begin ... //END` lines): move it into the block whole, never edit its lines.

```php
/**
 * License key constants
 */
//Begin Really Simple Security key
define('RSSSL_KEY', '...');
//END Really Simple Security key

// Perfmatters
define( 'PERFMATTERS_LICENSE_KEY', '...' );

// WPML
define( 'OTGS_INSTALLER_SITE_KEY_WPML', '...' );

// Cloudflare Turnstile
define( 'CF_TURNSTILE_SITE_KEY', '...' );
define( 'CF_TURNSTILE_SECRET_KEY', '...' );

/* That's all, stop editing! Happy publishing. */
```

Not this:

```php
// Perfmatters licence key as a constant: survives staging/live syncs and backup restores (OST #974737, 2026-10-19)
define( 'PERFMATTERS_LICENSE_KEY', '...' );
```

Before editing, back up the file outside the web root; after editing, run `php -l` on it and load the site.

## CSS comments

```css
/*
 * Short description of the section.
 */

/* === Header Styles === */
.site-header {
    background-color: #fff;
    border-bottom: 1px solid #ddd;
}

/* Center the site logo */
.site-header .logo {
    text-align: center;
}
```

## JavaScript comments

```javascript
// Short description of what the function does
function gdCustomFunction() {
    // Initialize variables
    let counter = 0;

    /*
     * Loop through items and perform an action
     */
    for ( let i = 0; i < items.length; i++ ) {
        console.log( items[i] );
    }
}
```
