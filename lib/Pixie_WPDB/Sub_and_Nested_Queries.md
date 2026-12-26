[Pixie WPDB](/lib/Pixie_WPDB/)

# Sub & Nested Queries

# Sub Queries

It is also possible to create a sub query to use as the "table".

```php
// Create an instance of a builder (static method not suitable)
$builder = new QueryBuilderHandler();

// Create the sub query
$sub_query = $builder
    ->table( 'table' )
    ->where( 'col', Binding::asString( 'a' ) );

// Put it all together
$count = $builder
    ->table( $builder->subQuery( $sub_query, 'count' ) )
    ->select( Raw::val( 'COUNT(*) AS field' ) )
    ->first();
```    

# Nested Where

Sometimes it is needed to make a nested where condition. To do this, you can pass a closure into the first parameter to handle this.
```php
/**
 * @param NestedCriteria $builder
 * @return void
 */
function( NestedCriteria $builder ): void
```

```php
QB::table('foo')
    ->where('key', '=', 'value')
    ->where(
        /**
         * @param \Closure( NestedCriteria $builder ): void
         * @return void
         */
        function( NestedCriteria $builder ): void{
            $builder->where('key2', '<>', 'value2');
            $builder->where('key3', '=', 'value3');
        }
    )
    ->get();
// Would result in the following query
"SELECT * FROM foo WHERE key = 'value' AND (key2 <> 'value2' AND key3 = 'value3')"
```
> Can also be used with `orWhere()` `whereNot()` and `orWhereNot()`, even supports JSON selectors.

```php
QB::table('foo')
    ->where('key', '=', 'value')
    ->where( 
        /**
         * @param \Closure( NestedCriteria $builder ): void
         * @return void
         */
        function( NestedCriteria $builder ): void {
            $builder->where('key2', '<>', 'value2')->orWhereNot('key3', 'value3');
        }
    )->get();
// Would result in the following query
"SELECT * FROM foo WHERE key = 'value' AND (key2 <> 'value2' OR NOT key3 = 'value3')"
```


# Grouped Join

It is possible to create joins with multiple conditions, this can be done with any existing (none json) join method ([join()](/lib/Pixie_WPDB/Query_Methods#join), [leftJoin()](/lib/Pixie_WPDB/Query_Methods#leftjoin), [rightJoin()](/lib/Pixie_WPDB/Query_Methods#rightjoin), [crossJoin()](/lib/Pixie_WPDB/Query_Methods#crossjoin) and [outerJoin()](/lib/Pixie_WPDB/Query_Methods#outerjoin))

Passing a closure as the second parameter, will allow the defining of multiple `on` conditions.
```php
/**
 * Closure for Join
 * @param JoinBuilder $builder 
 * @return void
 */
function(JoinBuilder $builder): void {
    /**
     * On condition
     * @param    string|Raw  $column    Column or expression for rows from table being joined
     * @param    string      $operator  Any valid MYSQL operators [=, !=, <, >]
     * @param    string|Raw  $value     Column or expression to join from existing table
     */
    $builder->on('table.col', '=', 'reference.col');

     /**
     * Or On condition
     * @param    string|Raw  $column    Column or expression for rows from table being joined
     * @param    string      $operator  Any valid MYSQL operators [=, !=, <, >]
     * @param    string|Raw  $value     Column or expression to join from existing table
     */
    $builder->orOn('table.col', '=', 'reference.col');
}
```

**example**
```php
// AND ON
QB::able('foo')
    ->lefJoin('bar', function (JoinBuilder $builder): void {
        $builder->on('bar.id', '!=', 'foo.id');
        $builder->on('bar.baz', '!=', 'foo.baz');
    });

"SELECT * FROM foo LEFT JOIN bar ON bar.id != foo.id AND bar.baz != foo.baz"

// OR ON
QB::able('foo')
    ->lefJoin('bar', function (JoinBuilder $builder): void {
        $builder->on('bar.id', '!=', 'foo.id');
        $builder->orOn('bar.baz', '!=', 'foo.baz');
    });

"SELECT * FROM foo LEFT JOIN bar ON bar.id != foo.id OR bar.baz != foo.baz"
```

> It is possible to grouped joins using type/methods which do not have helpers
```php
QB::table('foo')
    ->join('bar', function($builder){...}, null, null, 'STRAIGHT_JOIN')
```

---

# Sub Query Methods
> _Since v1.0.0_

Each of these takes another query, which can be a query builder, a `Raw` expression, SQL, or a closure that is given a new builder.

## whereExists()
> _Since v1.0.0_

Keeps rows where the sub query finds something. Also has `orWhereExists()`, `whereNotExists()` and `orWhereNotExists()`.

```php
public function whereExists(Closure|QueryBuilderHandler|Raw|string $query): QueryBuilderHandler
```
**Usage**
```php
QB::table('users')->whereExists(function (QueryBuilderHandler $query): void {
    $query->from('orders')->whereColumn('orders.user_id', 'users.id');
});
// SELECT * FROM users WHERE EXISTS (SELECT * FROM orders WHERE orders.user_id = users.id)
```

## fromSub()
> _Since v1.0.0_

Selects from the results of another query.

```php
public function fromSub(Closure|QueryBuilderHandler|Raw|string $query, string $as): QueryBuilderHandler
```
**Usage**
```php
$totals = QB::table('orders')->select(['user_id', 'SUM(price)' => 'spent'])->groupBy('user_id');

QB::table('orders')->fromSub($totals, 'totals')->where('spent', '>', 100);
// SELECT * FROM (SELECT user_id, SUM(price) AS spent FROM orders GROUP BY user_id) AS totals WHERE spent > 100
```

## joinSub()
> _Since v1.0.0_

Joins the results of another query. Also has `leftJoinSub()` and `rightJoinSub()`.

```php
public function joinSub(Closure|QueryBuilderHandler|Raw|string $query, string $as, string|Raw|Closure $key, ?string $operator = null, mixed $value = null, string $type = 'inner'): QueryBuilderHandler
```
**Usage**
```php
$latest = QB::table('orders')->select(['user_id', 'MAX(id)' => 'order_id'])->groupBy('user_id');

QB::table('users')->joinSub($latest, 'latest', 'latest.user_id', '=', 'users.id');
// SELECT * FROM users INNER JOIN (SELECT user_id, MAX(id) AS order_id FROM orders GROUP BY user_id) AS latest ON latest.user_id = users.id
```
> If the connection has a prefix, the alias is given it too. Use `latest.user_id` as normal, but include the prefix in any raw SQL.

# Unions
## union()
> _Since v1.0.0_

Adds the rows of another query, without duplicates. `unionAll()` keeps the duplicates. Any order or limit applies to the whole result.

```php
public function union(Closure|QueryBuilderHandler|Raw|string $query): QueryBuilderHandler
public function unionAll(Closure|QueryBuilderHandler|Raw|string $query): QueryBuilderHandler
```
**Usage**
```php
QB::table('members')->select('email')
    ->union(QB::table('subscribers')->select('email'))
    ->orderBy('email');
// SELECT email FROM members UNION SELECT email FROM subscribers ORDER BY email ASC
```
> Both queries must select the same number of columns.
