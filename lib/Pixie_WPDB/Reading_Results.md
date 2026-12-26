[Pixie WPDB](/lib/Pixie_WPDB/)

# Reading Results

> _Since v1.0.0_

These methods read a query's results in ways that `get()` and `first()` do not. None of them change the query, so it can be used again afterwards.

# value()

Returns one column from the first row, or `null` if there are no rows.

```php
/**
 * @param string|Raw $column
 * @return mixed
 */
public function value(string|Raw $column): mixed
```
**Usage**
```php
$email = QB::table('users')->where('id', 1)->value('email');

$newest = QB::table('users')->value(new Raw('MAX(created_at)'));
```
> If the query has its own `select()`, the column must be part of it.

# pluck()

Returns one column from every row. Pass a second column to use as the keys.

```php
/**
 * @param string|Raw      $column
 * @param string|Raw|null $key
 * @return array<int|string, mixed>
 */
public function pluck(string|Raw $column, string|Raw|null $key = null): array
```
**Usage**
```php
QB::table('users')->pluck('email');
// ['ann@example.com', 'bob@example.com']

QB::table('users')->pluck('email', 'id');
// [1 => 'ann@example.com', 2 => 'bob@example.com']
```

# exists()

Whether the query finds any rows. `doesntExist()` is the opposite.

```php
public function exists(): bool
public function doesntExist(): bool
```
**Usage**
```php
if (QB::table('users')->where('email', $email)->exists()) {
    // ...
}
```

# chunk()

Passes the rows to a callback a page at a time, so a large table never has to fit in memory. Return `false` from the callback to stop.

```php
/**
 * @param int     $count    The rows in each page
 * @param Closure $callback Given the rows and the page number
 * @return bool False if the callback stopped it
 */
public function chunk(int $count, Closure $callback): bool
```
**Usage**
```php
QB::table('users')->orderBy('id')->chunk(500, function (array $users, int $page): void {
    foreach ($users as $user) {
        // ...
    }
});
```
> The query must have an `orderBy()`, as without one rows could be missed or repeated. A `limit()` and `offset()` are respected.

## chunkById()

The same as `chunk()`, but each page starts after the last id of the page before. Use this if the callback updates or deletes the rows it is reading, as `chunk()` would then skip some.

```php
/**
 * @param int         $count    The rows in each page
 * @param Closure     $callback Given the rows and the page number
 * @param string      $column   A unique column
 * @param string|null $alias    The name of the column in the results, if it is different
 * @return bool False if the callback stopped it
 */
public function chunkById(int $count, Closure $callback, string $column = 'id', ?string $alias = null): bool
```
**Usage**
```php
QB::table('users')->where('active', 0)->chunkById(500, function (array $users): void {
    foreach ($users as $user) {
        QB::table('users')->where('id', $user->id)->delete();
    }
});
```
> This replaces any order the query has.

## each()

Passes every row to a callback, reading a page at a time. Return `false` to stop. The query must have an `orderBy()`.

```php
/**
 * @param Closure $callback Given the row and its position
 * @param int     $count    The rows to read at a time
 * @return bool False if the callback stopped it
 */
public function each(Closure $callback, int $count = 1000): bool
```

## lazy()

Loops over every row, reading a page at a time. The query must have an `orderBy()`.

```php
public function lazy(int $count = 1000): Generator
```
**Usage**
```php
foreach (QB::table('users')->orderBy('id')->lazy() as $user) {
    // ...
}
```

## cursor()

Loops over every row using a single query, creating each model only as it is reached.

```php
public function cursor(): Generator
```
> WPDB still holds every row in memory. Use `lazy()` for results that are too large for that.

# paginate()

Returns a page of results, along with the total number of rows. The first page is 1.

```php
public function paginate(int $perPage = 15, int $page = 1): Paginator
```
**Usage**
```php
$users = QB::table('users')->orderBy('name')->paginate(20, 2);

foreach ($users as $user) {
    // ...
}

$users->items();        // The rows on this page
$users->total();        // The rows on every page
$users->currentPage();  // 2
$users->lastPage();     // The number of the last page
$users->hasMorePages(); // true or false
$users->perPage();      // 20
count($users);          // The number of rows on this page
json_encode($users);    // Everything above, for an API
```

## simplePaginate()

The same as `paginate()`, but does not count every row, so it is faster on large tables. `total()` and `lastPage()` are `null`.

```php
public function simplePaginate(int $perPage = 15, int $page = 1): Paginator
```

## forPage()

Sets the `limit()` and `offset()` for a page, without running the query.

```php
public function forPage(int $page, int $perPage = 15): QueryBuilderHandler
```
**Usage**
```php
QB::table('users')->forPage(3, 10);
// SELECT * FROM users LIMIT 10 OFFSET 20
```

# toSql()

Returns the SQL with its placeholders. `toRawSql()` returns it with the values added.

```php
public function toSql(): string
public function toRawSql(): string
```

## dump()

Prints the SQL and carries on. `dd()` prints the SQL and stops.

```php
QB::table('users')->where('id', 1)->dump()->first();
```
