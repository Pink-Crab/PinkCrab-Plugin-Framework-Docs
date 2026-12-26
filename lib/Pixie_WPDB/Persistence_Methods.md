[Pixie WPDB](/lib/Pixie_WPDB/)

# Insert, Update & Delete

While this library is mostly aimed at writing complex queries more cleanly, you it also has a series of methods for adding/editing and removing rows from a table.

# insert()
```php
/**
 * @param array<int|string, mixed|mixed[]> $data either key=>value array for single or array of arrays for bulk
 *
 * @return int|int[]|mixed|null can return a single row id, array of row ids, null (for failed) or any other value short circuited from event
 */
public function insert($data)
```
You can add either single rows or groups of rows.

**Single Row**
```php
// Using un prepared values.
$id = QB::table('foo')->insert(['col1' => 'val1', 'col2' => 'val2']);
var_dump($id); // This would return the primary key for the row entered.

// Using bindings to ensure values are passed through wpdb::prepare()
$id = QB::table('foo')->insert([
    'col1' => Binding::asString($val1), 
    'col2' => new Binding($val2, Binding::STRING)
]);
// INSERT INTO foo (col1,col2) VALUES ('$val1','$val2')


// You can also pass in RAW values if you need to call MYSQL functions or constants.
$id = QB::table('foo')->insert([
    'col1' => Raw::val('NOW()'), 
    'col2' => new Raw('CURRENT_TIMESTAMP')
]);
// INSERT INTO foo (col1,col2) VALUES (NOW(),CURRENT_TIMESTAMP)
```

**Multiple Rows**

## insertIgnore()

Takes the same data as `insert()`, but any row which would cause a duplicate key error is skipped.

```php
QB::table('foo')->insertIgnore(['name' => 'Sana', 'description' => 'Blah']);
// INSERT IGNORE INTO foo (name,description) VALUES ('Sana','Blah')
```

## insertOnDuplicateKey()

It is possible to make of `ON DUPLICATE KEY UPDATE` to handle attempting to create a value in which any `KEY(PRIMARY or UNIQUE)` already exists.
```php
/**
 * @param array<string, mixed> $data
 * @return QueryBuilderHandler
 */
public function onDuplicateKeyUpdate(array $data): QueryBuilderHandler
```

**example**
| id | email | counter |
| --- |---|---|
|1 | me@me.com | 10|
|2 | you@you.com | 15|

id = **PRIMARY KEY**   
email = **UNIQUE KEY** 

```php
// Add to counter
$count = 5;

QB::table('mock_unique')
    ->onDuplicateKeyUpdate([
        'email' => 'me@me.com',
        'counter' => (QB::table('mock_unique')->find('me@me.com', 'email')->counter + $count)
    ])
    ->insert([
        'email' => 'me@me.com',
        'counter' => $count
    ]);

// RESULT :: {id: 1, email: 'me@me.com', counter: 15}
```
> In the above example, as me@me.com is already in the DB (with email as unique column), we add 5 to current count (10), rather insert as 5.

---

# update()

You can update any number of columns, based on the conditions defined in the query. 

```php
/**
 * @param array<string, mixed> $data
 *
 * @return int|null Number of row effected, null for none.
 */
public function update(array $data): ?int
```
**example**

| id |  email | campaign | sent |
| --- |---|---|---|
|1 | me@me.com | silver | false |
|2 | you@you.com | silver | false |
|3 | someone@else.com | gold | false |
|4 | joe@blogss.com | bronze | false |
```php
// All none bronze campaigns.
$updated = QB::table('subscribers')
    ->where('campaign', '!=', 'bronze')
    ->update(['sent' => true]);

// Returns the row updated count = 3 (1,2,3);
var_dump($updated); 

```
# updateOrInsert()

This allows for the passing a set of criteria which if matched will update the passed values, or create.

```php
/**
 * @param array<string, mixed> $attributes Conditions to check
 * @param array<string, mixed> $values     Values to add/update
 *
 * @return int|int[]|null will return row id for insert and null for success/fail on update
 */
public function updateOrInsert(array $attributes, array $values = [])
```
**Example**
| id | email | score |
| --- |---|---|
|1 | me@me.com | 10|
|2 | you@you.com | 15|

```php
// Update with matching
QB::table('scores')
    ->updateOrInsert(['email' => 'me@me.com'], ['score' => 20, 'email' => 'me@me.com']);
// Score for me@me.com would now be 20

// Insert as no matching
QB::table('scores')
    ->updateOrInsert(['email' => 'someone@else.com'], ['score' => 30, 'email' => 'someone@else.com']);
// Would insert ['email' => 'someone@else.com', 'score' => 30]
```
> The attributes passed are treated as `where($key => $value)`, so this could update multiple rows. Works best where the attributes are `KEY`s

---

# delete()

Like update, it is possible to create a query with a set of conditions and have resulting rows deleted.

```php
/**
 * @return mixed number of rows effected or shortcircuited response
 */
public function delete()
```
**Example**  
| id |  email | campaign | sent |
| --- |---|---|---|
|1 | me@me.com | silver | true |
|2 | you@you.com | silver | false |
|3 | someone@else.com | gold | true |
|4 | joe@blogss.com | bronze | true |
```php
$deleted = QB::table('subscribers')
    ->where('campaign', '!=', 'gold')
    ->where('sent', true) // AND WHERE
    ->delete();

// Returns the row deleted count = 2 (1,4);
var_dump($deleted);
```

`limit()` can be used to set the most rows to delete.
```php
QB::table('foo')->limit(5)->delete();
// DELETE FROM foo LIMIT 5
```
> Please use version 0.2.1 or later, earlier versions ignore the limit and delete every matching row.

---

# increment()
> _Since v1.0.0_

Adds to a column in every matching row. `decrement()` takes away. Other columns can be updated at the same time.

```php
public function increment(string $column, int|float $amount = 1, array $extra = []): ?int
public function decrement(string $column, int|float $amount = 1, array $extra = []): ?int
```
**Usage**
```php
QB::table('posts')->where('id', 1)->increment('views');
// UPDATE posts SET views=views + 1 WHERE id = 1

QB::table('stock')->where('id', 1)->decrement('quantity', 5, ['status' => 'sold']);
// UPDATE stock SET quantity=quantity - 5,status='sold' WHERE id = 1
```

# insertUsing()
> _Since v1.0.0_

Inserts the results of another query, and returns the number of rows added.

```php
public function insertUsing(array $columns, Closure|QueryBuilderHandler|Raw|string $query): mixed
```
**Usage**
```php
QB::table('archive')->insertUsing(['id', 'title'], QB::table('posts')->select(['id', 'title'])->where('year', 2020));
// INSERT INTO archive (id, title) SELECT id, title FROM posts WHERE year = 2020
```

# truncate()
> _Since v1.0.0_

Removes every row from the table and resets its auto increment.

```php
public function truncate(): bool
```
**Usage**
```php
QB::table('logs')->truncate();
// TRUNCATE TABLE logs
```
> This can not be rolled back, and does not fire any [events](/lib/Pixie_WPDB/Query_Events).
