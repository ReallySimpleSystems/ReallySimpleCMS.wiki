<sup>Navigate: [Home](../wiki) / [Classes](../wiki/classes) / Query</sup>

```php
class Query {}
```
The core class for making database queries. [View full source](../blob/master/includes/class-query.php).

## Properties
```php
private object $conn
```
The database connection.
- Added: `Alpha 1.0.0`
- [View source](../blob/master/includes/class-query.php#L)

```php
public bool $conn_status
```
The database connection status.
- Added: `Alpha 1.3.0`
- [View source](../blob/master/includes/class-query.php#L)

## Methods
### Public methods
```php
public function __construct()
```
Class constructor. Initializes the database connection.
- Added: `Alpha 1.0.0`
- Params:
  - none
- [View source](../blob/master/includes/class-query.php#L)

```php
public function select($table, $cols = '*', $where = array(), $order_by = '', $order = 'ASC', $limit = ''): int|array
```
Select one or more rows from the database and return them.
- Added: `Alpha 1.1.0`
- Params:
  - `string $table` &mdash; The table name.
  - `string|array $cols` (optional) &mdash; The column(s) to query.
  - `array $where` (optional) &mdash; The where clause.
  - `string $order_by` (optional) &mdash; The column to order results by.
  - `string $order` (optional) &mdash; The sort order (`ASC|DESC`).
  - `string|array $limit` (optional) &mdash; Limit the results.
- Return: `int|array`
- [View source](../blob/master/includes/class-query.php#L)