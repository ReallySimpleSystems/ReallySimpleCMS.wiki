<sup>Navigate: [Home](../wiki) / [Classes](../wiki/classes) / Menu</sup>

```php
class Menu {}
```
The core class for menus. [View full source](../blob/master/includes/class-menu.php).

## Methods
### Public methods
```php
public function getMenu(string $slug): void
```
Construct a nav menu.
- Added: `Alpha 2.2.2`
- Params:
  - `string $slug` &mdash; The menu's slug.
- [View source](../blob/master/includes/class-menu.php#L16-L99)

```php

```
- [View source](../blob/master/includes/class-menu.php#L)

```php

```
- [View source](../blob/master/includes/class-menu.php#L)

### Private methods
```php
private function isCurrentPage(string $uri): bool
```
Check whether a menu item's URI matches the current page URI.
- Added: `Alpha 2.2.3`
- Params:
  - `string $uri` &mdash; The page URI.
= Return: `bool`
- [View source](../blob/master/includes/class-menu.php#L109-L114)

```php
private function menuItemHasChildren(int $id): bool
```
- Added: `Alpha 2.2.2`
- Params:
  - `int $id`
- Return: `bool`
- [View source](../blob/master/includes/class-menu.php#L139-L144)

```php
private function menuItemHasParent(int $id): bool
```
Check whether a menu item has a parent.
- Added: `Alpha 2.2.2`
- Params:
  - `int $id` &mdash; The menu item's id.
- Return: `bool`
- [View source](../blob/master/includes/class-menu.php#L124-L129)

menuItemHasParent
menuItemHasChildren
getMenuItemMeta
getMenuItemParent
getMenuItemDescendants