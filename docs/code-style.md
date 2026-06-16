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
