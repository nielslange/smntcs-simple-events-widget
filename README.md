# SMNTCS Simple Events Widget

![Support Level](https://img.shields.io/badge/support-active-green.svg)
![Build Status](https://github.com/nielslange/smntcs-simple-events-widget/actions/workflows/test.yml/badge.svg)
![GPLv2 License](https://img.shields.io/github/license/nielslange/smntcs-simple-events-widget.svg)
![Compatible to WordPress version](https://img.shields.io/wordpress/plugin/tested/smntcs-simple-events-widget.svg)
![Compatible to PHP version](https://img.shields.io/wordpress/plugin/required-php/smntcs-simple-events-widget.svg)
![Downloads](https://img.shields.io/wordpress/plugin/dt/smntcs-simple-events-widget.svg)
![Plugin Version](https://img.shields.io/wordpress/plugin/v/smntcs-simple-events-widget.svg)
![Tag Version](https://img.shields.io/github/tag/nielslange/smntcs-simple-events-widget.svg)

Add event dates to your content and list upcoming or past events in a classic sidebar widget.

**SMNTCS Simple Events Widget** is a lightweight way to pin calendar dates to individual posts, pages, or WooCommerce products and show them in the sidebar when visitors browse your site.

You pick a start date and, if you want, an end date, right in the editor. Then you drop the **Simple Events Widget** into a widget area and choose whether to show what is still ahead, what has already passed, or both. You can show only the start date or start and end together, change the sort order, add a line break before the title, and dates follow your site’s language and date format.

- Event fields (with date picker) on posts, pages, and on products when WooCommerce is active
- Widget: upcoming events, previous events, or both
- Display start date only or start and end date
- Sort order and optional line break between date and title
- Classic WordPress widget—use **Customize → Widgets** or your theme’s widget regions

## Installation

1. Upload `smntcs-simple-events-widget` to the `/wp-content/plugins/` directory.
2. Activate the plugin through the `Plugins` menu in WordPress.
3. Go to post or page and provide a start date of the event.
4. If wanted, also provide an end date of the event.
5. Go to `Customize » Widgets`, add the `Simple Events Widget` to the required sidebar.
6. Adjust the widget settings according to your needs.

## Custom post types

To add the Event meta box to an already registered `workshop` post type and include its events in the widget, add this filter to a site-specific plugin or your child theme's `functions.php` file.

```php
add_filter( 'smntcs_simple_events_post_types', function ( $post_types ) {
	$post_types[] = 'workshop';
	return $post_types;
} );
```

## Plugin page

You can find the plugin on [Wordpress.org](https://wordpress.org/plugins/smntcs-simple-events-widget/).

## Changelog

### 2.9 (2026.10.04)

- Fix a fatal error when saving a post with an event date on sites whose date format isn't dd-mm-yyyy

### 2.8 (2026.09.27)

- Rewrite the plugin description

### 2.7 (2026.09.26)

- Test up to WordPress 7.1
- Update development dependencies and GitHub Actions

### 2.6 (2026.08.14)

- Tested up to WordPress 7.0

### 2.5 (2025.03.25)

- Tested up to WordPress 6.9
- Add widget options for event sort order and line break between date and title
- Use date_i18n for localized date output
- Include WooCommerce products when querying events
- Update Composer dev dependencies; replace phpcs.dist.xml with phpcs.xml; refresh GitHub Actions

### 2.4 (2025.03.23)

- Tested up to WordPress 6.8

### 2.3 (2024.04.07)

- Tested up to WordPress 6.5

### 2.2 (2023.11.12)

- Fix datepicker issue

### 2.1 (2023.11.12)

- Convert to OOP

### 2.0 (2023.10.28)

- Fix i18n issue

### 1.9 (2023.10.21)

- Tested up to WordPress 6.4

### 1.8 (2023.05.28)

- Fix warning when regarding undefined array key

### 1.7 (2023.05.07)

- Only execute plugin on posts and pages
- Remove line break after event list

### 1.6 (2023.05.07)

- Show message when no events are available.
- Tested up to WordPress 6.2

### 1.5 (2022.12.03)

- Tested up to WordPress 6.1

### 1.4 (2022.05.29)

- Tested up to WordPress 6.0

### 1.3 (2022.01.01)

- Tested up to WordPress 5.9

### 1.2 (2019.12.31)

- Tested up to WordPress 5.8

### 1.1 (2019.02.19)

- Tested up to WordPress 5.0

### 1.0 (2018.04.09)

- Initial release
