# Helpers
___

This documentation provides an overview of the Helper Functions available in the `Helpers` trait of the WordPress Starter Theme. These functions can be used for various tasks like dependency management, image handling, loading components, creating custom post types, and more.

## Table of Contents

- [Dependency Management](#dependency-management)
  - [add_dependency](#add_dependency)
  - [use_dependency](#use_dependency)
- [Images](#images)
  - [img](#img)
  - [img_url](#img_url)
  - [svg](#svg)
- [Components](#components)
  - [load_component](#load_component)
- [WordPress Related](#wordpress-related)
  - [create_cpt](#create_cpt)


## Dependency Management

### add_dependency

Registers a dependency with the given handle, style source, and script source.

```php
public static function add_dependency($handle, $style_src = "", $script_src = "", $scripts_args = array(), $inFooter = true)
```
**Parameters**
$handle (string): The unique handle for the dependency.
$style_src (string): The URL of the stylesheet to register for the dependency.
$script_src (string): The URL of the script to register for the dependency.
$scripts_args (array) Optional: An array of arguments to pass to the wp_register_script() dependencies array.
$in_footer (bool) _Optional_: Whether to enqueue the script before `</body>` instead of in the `<head>`. Default 'true'.

### use_dependency

Enqueues the styles and scripts for the given dependency.

```php
public static function use_dependency($handle)
```

**Parameters**
$handle (string): The unique handle for the dependency.
