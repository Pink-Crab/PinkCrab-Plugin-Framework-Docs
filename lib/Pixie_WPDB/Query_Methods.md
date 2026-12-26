[Pixie WPDB](/lib/Pixie_WPDB/)

# Query Methods

# table()
> Also includes `from()`

This not only allows for the defining of which table(s) will be the start of our query but also the start of a new query

## from()

If you wish to add additional tables to the query, please use `from()` which follows the same parameters as `table()`

```php
/**
 * @param string|Raw  $table  Each table name used  
 * @return QueryBuildHandler
 */
public function table(...$table): QueryBuilderHandler
```

**Usage**
```php
// Assign multiple tables in a single call
$builder->table('foo', 'bar', 'baz')->get();

// As multiple calls.
$builder->table('foo')
    ->from('bar')
    ->from('baz', 'daz')
    ->get();

// These would both result in 
"SELECT * FROM foo, bar, baz, 'daz'"

// With table alias
$builder->table('foo AS f')->get();
"SELECT * FROM foo AS f"

// This also works with defined prefix in connection.
# with 'p_' as a prefix
$builder->table('foo AS f')->get();
"SELECT * FROM p_foo AS f"

// Since v0.2.0 a table may also be aliased with the ['table' => 'alias'] syntax.
$builder->table(['foo' => 'f'])->get();
"SELECT * FROM foo AS f"

// Any defined prefix is applied to the table, not the alias.
# with 'p_' as a prefix
$builder->table(['foo' => 'f'])->get();
"SELECT * FROM p_foo AS f"
```

> The same `['table' => 'alias']` syntax can be used for join tables, see [`join()`](/lib/Pixie_WPDB/Query_Methods#join).

---

# when()
> _Since v0.2.0_

Conditionally apply modifications to the query (Eloquent style). When `$condition` is truthy the `$onTrue` closure is invoked with the query builder; otherwise the optional `$onFalse` closure is invoked. The builder is returned for fluent chaining (or whatever the invoked closure returns, if it returns a value).

```php
/**
 * @param bool         $condition  Whether to apply the $onTrue branch
 * @param Closure      $onTrue     Applied when $condition is true, receives the builder
 * @param Closure|null $onFalse    Applied when $condition is false, receives the builder
 * @return QueryBuildHandler
 */
public function when(bool $condition, Closure $onTrue, ?Closure $onFalse = null): QueryBuilderHandler
```

**Usage**
```php
$onlyPublished = true;

$builder->table('posts')
    ->when($onlyPublished, function ($query) {
        $query->where('post_status', '=', 'publish');
    })
    ->get();

"SELECT * FROM posts WHERE post_status = 'publish'"

// With a false branch
$builder->table('posts')
    ->when(
        $showArchived,
        fn($query) => $query->where('post_status', '=', 'publish'),
        fn($query) => $query->where('post_status', '=', 'archived')
    )
    ->get();
```

---

# asObject()
It is possible to return your results back in as an object, you can read more about it on the [Result Hydration](/lib/Pixie_WPDB/Result_Hydration) page.
```php
/**
 * @param class-string      $className        The fully namespaced name of the object
 * @param array<int, mixed> $constructorArgs  Array of any values needed to construct the object.
 * @return QueryBuilderHandler
 */
public function asObject($className, $constructorArgs = array()): QueryBuilderHandler
```
**example**
```php
$model = QB::table( 'my_table' )->asObject(MyModel::class)->select( 'id' )->first();

var_dump($model);
/*
object(MyModel)#1 (2) {
  ["id"] => int(1)
  ["name"] => string(5) "Glynn"
}
*/
```


---

# select()
> Also includes `selectDistinct()`

Used to specify the columns of data to return. 

> Defaults to '*' if not set

```php
/**
 * @param string[]|string|Raw  $field  Fields to be selected. 
 * @return QueryBuildHandler
 */
public function select(...$field): QueryBuilderHandler
```
**Usage**
```PHP
// Single column
QB::table( 'my_table' )->select( 'id' );
"SELECT id FROM my_table"

// Single Column from within JSON Document
QB::table('foo')->select(['column->someObj->a' => 'jsonAlias']);

// Multiple
QB::from('foo')->select( 'mytable.myfield1', 'mytable.myfield2', 'another_table.myfield3' );
"SELECT mytable.myfield1, mytable.myfield2, another_table.myfield3 FROM foo"

// With Alias
QB::table( 'my_table' )->select( ['userID' => 'id', 'parentUserID' => 'parent'] );
"SELECT userID AS id, parentUserID AS parent from my_table"
```

Using select method multiple times `select( 'a' )->select( 'b' )` will also select `a` and `b` . Can be useful if you want to do conditional selects (within a PHP `if` ).

```PHP
$builder = QB::table('foo')->select('colA');
if(thing()){
    $builder->select('colB');
}
```
> [related selectJson() docs](/lib/Pixie_WPDB/Json_Methods#selectjson)
## selectDistinct()
```php
/**
 * @param string[]|string|Raw  $field  Fields to be selected. 
 * @return QueryBuildHandler
 */
public function selectDistinct(...$field): QueryBuilderHandler
```

```PHP
QB::table('foo')->selectDistinct( 'mytable.myfield1', 'mytable.myfield2');
```

Adds DISTINCT to the select query `SELECT DISTINCT mytable.myfield1, mytable.myfield2`


---

# get()

Once you have built your queries conditions (see Where & Join), you can retrieve your results.

```php
/**
 * @return array<mixed,mixed>|null
 */
public function get()
```
**Usage**
```PHP
$results = QB::table('my_table')->where('name', '=', 'Sana')->get();
// You can loop through it like:
foreach ($results as $row) {
    echo $row->name;
}
```


---

## first()
```php
/**
 * @return array<mixed,mixed>|object|null
 */
public function first()
```
**Usage**
```PHP
$query = QB::table('my_table')->where('name', '=', 'Sana');
$row = $query->first();
```
Returns the first row, or null if there is no record. Using this method you can also make sure if a record exists. Access these like `echo $row->name` .


---

# find()

Acts a shortcut for a simple WHERE condition, with a single result. By default assumes 'id' field, but can be set to any

```php
/**
 * @return array<mixed,mixed>|object|null
 */
public function find($value, $fieldName = 'id')
```
**Usage**
```PHP
$user = QB::table('users')->find(12);
"SELECT * FROM users WHERE id = 12 LIMIT 1"

$user = QB::table('users')->find(12, 'userId');
"SELECT * FROM users WHERE userId = 12 LIMIT 1"
```



## findAll()

Same as `find()` but not limited to the first row.
```php
/**
 * @return array<mixed,mixed>|object|null
 */
public function findAll($value, $fieldName = 'id')
```
**Usage**
```PHP
$user = QB::table('users')->findAll(12);
"SELECT * FROM users WHERE id = 12"

$user = QB::table('users')->findAll(12, 'userId');
"SELECT * FROM users WHERE userId = 12"
```


---

## findOrFail()

A version of `find()` that will throw an exception if no result found.


---

# count()

This will return a count of the number of row returned by the query.

```php
/**
 * @param string $field
 * @return int
 */
public function count(string $field = '*'): int
```
> If you pass a different field, it must either be a field that is defined in the query  

**Data**
| id | name | team | scored | played |
| ----------- | ----------- |----------- |----------- |----------- |
| 1 | Jon | Team A | 12 | 2 |
| 2 | Sam | Team A | 34 | 5 |
| 3 | Dave | Team B | 12 | 7 |
| 4 | Mike | Team B | 23 | 12 |
| 5 | James | Team A | 11 | 15 |
| 4 | Dexter | Team B | 9 | 5 |

**Usage**
```PHP
$playerCount = $query = QB::table('players')
    ->where('team', '=', 'Team A')
    ->count();
// 3
```



## average()
Would return the average over the defined column. Column selected must be present in the query,if not using the '*' wildcard for select().

```php
/**
 * @param string $field
 * @return float
 */
public function average(string $field): float
```
**Usage**
```PHP
$avg = QB::table('players')
    ->select('team','scored')
    ->where('team', 'Team B')
    ->average('scored');
// 12 + 23 + 9 = 44 | 44 / 3 = 14.66666
```


## min()
Returns the lowest value from the defined column. Column selected must be present in the query,if not using the '*' wildcard for select().

```php
/**
 * @param string $field
 * @return float
 */
public function min(string $field): float
```
**Usage**
```PHP
$min = QB::table('players')
    ->where('played', '>', 6)
    ->min('scored');
// 3:12, 4:23, 5:11 = 11
```



## max()

Returns the highest value from the defined column. Column selected must be present in the query,if not using the '*' wildcard for select().

```php
/**
 * @param string $field
 * @return float
 */
public function max(string $field): float
```
**Usage**
```PHP
$min = QB::table('players')
    ->where('scored', '<', 20)
    ->max('played');
// 2,7,15,5 = 15
```



## sum()
Returns the total value from the defined column. Column selected must be present in the query,if not using the '*' wildcard for select().

```php
/**
 * @param string $field
 * @return float
 */
public function sum(string $field): float
```
**Usage**
```PHP
$min = QB::table('players')
    ->where('team',  'Team A')
    ->sum('scored');
// 12 + 34 + 11 = 57
```


---

# offset()

You can define the offset to return the results from.

```php
/**
 * @param int $offset
 * @return QueryBuilderHandler
 */
public function offset(int $offset): QueryBuilderHandler
```
**Usage**
```PHP
QB::table('players')
    ->offset(12)
    ->get();
// SELECT * FROM players OFFSET 12
```

---

# limit()

You can limit the number of results that are returned

```php
/**
 * @param int $limit
 * @return QueryBuilderHandler
 */
public function limit(int $limit): QueryBuilderHandler
```
**Usage**
```PHP
QB::table('players')
    ->limit(12)
    ->get();
// SELECT * FROM players LIMIT 12

```


---

# orderBy()

It is possible to order the results by single or multiple columns in either direction. 

```php
/**
 * @param string|array<string|int, string|Raw> $fields            Fields to order by
 * @param string                               $defaultDirection  Direction to order by, if not defined
 * @return QueryBuilderHandler
 */
public function orderBy($fields, string $defaultDirection = 'ASC'): QueryBuilderHandler
```
**Single Column**

```php
// ASC Direction by default.
QB::table('my_table')
    ->orderBy('created_at');

// You can change direction using.
QB::table('my_table')
    ->orderBy(['created_at' => 'DESC'])

// If you wish to use a Raw expression, you can set the direction using the
// default direction.
QB::table('my_table')
    ->orderBy(new Raw('column = %s',['foo']), 'DESC')
// ORDER BY column = 'foo' DESC
```

 **Multiple Columns**

```php
// ASC Direction by default.
$results = QB::table('my_table')
    ->orderBy(['points','goals']);
    
// This allows adding additional sorting rules conditionally.
$query = QB::table('my_table')->orderBy('points', 'DESC');
if( 1==1 ){
    $query->orderBy('goals', 'DESC');
}
$results = $query->get();

// Order by JSON
QB::table('my_table')
    ->orderBy(['jsonData->post_data->upvotes' => 'DESC'])
    ->orderBy(['jsonData->post_data->downvotes' => 'ASC'])
```
> Additional `orderByJson()` docs can be [found here](/lib/Pixie_WPDB/Json_Methods#orderbyjson)


---

# groupBy()
You can group your results when used with joins and other expressions.
```php
 /**
 * @param string|string[] $field either the single field or an array of fields
 * @return QueryBuilderHandler
 */
public function groupBy($field): QueryBuilderHandler
```
**Example**
```php
$customersInCountries = QB::table('Customers')
    ->select(new Raw('COUNT(CustomerID)'), 'Country')
    ->groupBy('Country')
    ->get();
// SELECT COUNT(CustomerID), Country FROM Customers GROUP BY Country;

QB::table('Customers')
    ->select('COUNT(CustomerID)', 'Country')
    ->groupBy('Country')
    ->orderBy(Raw::val('COUNT(CustomerID)'), 'DESC')
    ->get();

// SELECT COUNT(CustomerID), Country FROM Customers GROUP BY Country ORDER BY COUNT(CustomerID) DESC
```


---

# having()

You have full access to having, allowing for single or multiple conditions

```php
 /**
 * @param string|string[]|Raw|Raw[]  $key       The column to reference
 * @param string                     $operator  =, <>, >, < 
 * @param mixed                      $value     The value to look for
 * @param string                     $joiner    If used on second having statement, the method to join with.
 * @return QueryBuilderHandler
 */
public function having($key, string $operator, $value, string $joiner = 'AND'): QueryBuilderHandler
```
**examples**
```php
// Using SUM function
QB::table('order_details')
    ->select(['product', 'SUM(quantity)' => '"Total quantity"'])
    ->groupBy('product')
    ->having('SUM(quantity)', '>', 10)
    ->get();
// SELECT product, SUM(quantity) AS "Total quantity" FROM order_details GROUP BY product HAVING SUM(quantity) > 10

// Group by multiple 
QB::table('movies')
    ->select('category_id', 'year_released')
    ->groupBy('year_released')
    ->having('category_id', '<', 4)
    ->having('category_id', '>', 2);
//SELECT category_id, year_released FROM movies GROUP BY year_released HAVING category_id < 4 AND category_id > 2
```

## orHaving()
The same as `having()` but uses `OR` as it joiner. 
```php
/**
 * @param string|string[]|Raw|Raw[]  $key       The column to reference
 * @param string                     $operator  =, <>, >, < 
 * @param mixed                      $value     The value to look for
 * @return QueryBuilderHandler
 */
    public function orHaving($key, $operator, $value): QueryBuilderHandler
```
**examples**
```php
QB::table('movies')
    ->select('category_id', 'year_released')
    ->groupBy('year_released')
    ->having('category_id', '<', 4)
    ->orHaving('category_id', '>', 2);
//SELECT category_id, year_released FROM movies GROUP BY year_released HAVING category_id < 4 OR category_id > 2
        
```

---

# where()

It is possible to define a where condition as part of a query. Basic syntax is `(fieldname, operator, value)`, if you give two parameters then = operator is assumed. So where`('name', 'Glynn')` and where`('name', '=', 'Glynn')` is the same.

```php
/**
 * @param string|Raw|Closure(NestedCriteria):void        $key       The field key to use to match
 * @param string|mixed|null $operator  Can be used as value, if 3rd arg not passed
 * @param mixed $value
 * @return QueryBuilderHandler
 */
public function where($key, $operator, $value ): QueryBuilderHandler
```
**Usage**
```PHP
// Simple where without operator
QB::table('players')->where('team',  'Team A')->get();
// SELECT * FROM players WHERE team = 'Team A';

// Simple where with operator
QB::table('players')->where('team', '<>', 'Team B')->get();
// SELECT * FROM players WHERE team <> 'Team B';

// Simple where using JSON arrow selectors
QB::table('players')->where('column->keyA->keyB', 'foo')->get();
```
> [related whereJson() docs](/lib/Pixie_WPDB/Json_Methods#wherejson)

When adding more than 1 where clause, the default joiner used is `AND`
```PHP
// Simple where without operator
QB::table('players')
    ->where('team',  'Team A')
    ->where('position', '<>', 'goalkeeper')
    ->get();
// SELECT * FROM players WHERE team = 'Team A' AND position <> goalkeeper;
```
> The first WHERE conditions `joiner` is ignored in final query. 

## orWhere()

The same as `where()` but uses `OR` as it joiner. 

```php
/**
 * @param string|Raw|Closure(NestedCriteria):void        $key       The field key to use to match
 * @param string|mixed|null $operator  Can be used as value, if 3rd arg not passed
 * @param mixed $value
 * @return QueryBuilderHandler
 */
public function orWhere($key, $operator, $value ): QueryBuilderHandler
```
**Usage**
```php
// As mentioned above, the first where statements joiner is ignored, so use where first
QB::table('players')
    ->where('team',  'Team A')
    ->orWhere('team',  'Team B')
    ->get();
// SELECT * FROM players WHERE team = 'Team A' OR team = 'Team B';

// Remember to use BINDINGS if the value comes from any remote source (REST, Database or User Input)

QB::table('players')
    ->where('team',  'Team A')
    ->orWhere('team',  Binding::asString($userInput)) // Assuming $userInput = 'Team C' 
    ->get();
//SELECT * FROM players WHERE team = 'Team A' OR team = 'Team C';
```

> JSON arrow selectors are allows in keys, we also have JSON Helper methods [`whereJson()`](/lib/Pixie_WPDB/Json_Methods#wherejson) & [`orWhereJson()`](/lib/Pixie_WPDB/Json_Methods#wherejson) 


---

# whereNot()

Helps to apply `WHERE NOT` to the query.
```php
/**
 * @param string|Raw|Closure(NestedCriteria):void        $key       The field key to use to match
 * @param string|mixed|null $operator  Can be used as value, if 3rd arg not passed
 * @param mixed $value
 * @return QueryBuilderHandler
 */
public function whereNot($key, $operator, $value ): QueryBuilderHandler
```
**Usage**
```PHP
// Simple where without operator
QB::table('players')->whereNot('team',  'Team A')->get();
// SELECT * FROM players WHERE NOT team = 'Team A';

// Simple where with operator
QB::table('players')->whereNot('team', '<>', 'Team B')->get();
// SELECT * FROM players WHERE NOT team <> 'Team B';

// Simple where using JSON arrow selectors
QB::table('players')->where('column->keyA->keyB', 'foo')->get();
```
> [related whereNotJson() docs](/lib/Pixie_WPDB/Json_Methods#wherenotjson)  

## orWhereNot()

The same as `whereNot()` but uses `OR` as it joiner. 

```php
/**
 * @param string|Raw|Closure(NestedCriteria):void        $key       The field key to use to match
 * @param string|mixed|null $operator  Can be used as value, if 3rd arg not passed
 * @param mixed $value
 * @return QueryBuilderHandler
 */
public function orWhereNot($key, $operator, $value ): QueryBuilderHandler
```
**Usage**
```php
// As mentioned above, the first where statements joiner is ignored, so use where first
QB::table('players')
    ->whereNot('team',  'Team A')
    ->orWhereNot('team',  'Team B')
    ->get();
// SELECT * FROM players WHERE NOT team = 'Team A' OR NOT team = 'Team B';

// Remember to use BINDINGS if the value comes from any remote source (REST, Database or User Input)

QB::table('players')
    ->whereNot('team',  'Team A')
    ->orWhereNot('team',  Binding::asString($userInput)) // Assuming $userInput = 'Team C' 
    ->get();
//SELECT * FROM players WHERE NOT team = 'Team A' OR NOT team = 'Team C';
``` 


---

# whereNull()

Checks if a columns value is null 
```php
/**
 * @param string|Raw|Closure(NestedCriteria):void  $key  The field key to use to match
 * @return QueryBuilderHandler
 */
public function whereNull($key): QueryBuilderHandler
```
**Usage**
```php
// Will filter the table where teams value is NOT NULL
QB::table('players')
    ->whereNull('team')
    ->get();
// SELECT * FROM players WHERE team IS NULL;

// Can also be used with JSON array selectors.
QB::table('players')
    ->whereNull('column->keyA->keyB')
    ->get();
```

## orWhereNull()

The same as `whereNull()` but uses `OR` as it joiner. 

Checks if a columns value is null 
```php
/**
 * @param string|Raw|Closure(NestedCriteria):void  $key  The field key to use to match
 * @return QueryBuilderHandler
 */
public function orWhereNull($key): QueryBuilderHandler
```
**Usage**
```php
// Will filter the table where either teams OR bar values are NULL
QB::table('players')
    ->whereNull('team')
    ->orWhereNull('bar')
    ->get();
// SELECT * FROM players WHERE team IS NULL OR bar IS NULL;

// Can also be used with JSON array selectors.
QB::table('players')
    ->whereNull('column->keyA->keyB')
    ->get();
```

---

# whereNotNull()

Checks if a columns value is NOT null
```php
/**
 * @param string|Raw|Closure(NestedCriteria):void  $key  The field key to use to match
 * @return QueryBuilderHandler
 */
public function whereNotNull($key): QueryBuilderHandler
```
**Usage**
```php
// Will filter the table where teams value is NOT NULL
QB::table('players')
    ->whereNotNull('team')
    ->get();
// SELECT * FROM players WHERE team IS NOT NULL;

// Can also be used with JSON array selectors.
QB::table('players')
    ->whereNotNull('column->keyA->keyB')
    ->get();
```
## orWhereNotNull()

The same as `whereNotNull()` but uses `OR` as it joiner. 
```php
/**
 * @param string|Raw|Closure(NestedCriteria):void  $key  The field key to use to match
 * @return QueryBuilderHandler
 */
public function OrWhereNotNull($key): QueryBuilderHandler
```
**Usage**
```php
// Will filter the table where either teams OR bar values are NULL
QB::table('players')
    ->whereNull('team')
    ->orWhereNull('bar')
    ->get();
// SELECT * FROM players WHERE team IS NOT NULL OR bar IS NOT NULL;
```


---

# whereIn()

It is possible to create a WHERE IN condition

```php
/**
 * @param string|Raw|Closure(NestedCriteria):void  $key  The field key to use to match
 * @param mixed[] $values The collection of values to looks for a match
 * @return QueryBuilderHandler
 */
public function whereIn($key, $values): QueryBuilderHandler
```
**Usage**
```php
QB::table('players')
    ->whereIn('team', ['Team A', 'Team B'])
    ->get();
// SELECT * FROM players WHERE team IN ('Team A', 'Team B');

// Can be applied to multi conditions.
QB::table('players')
    ->whereIn('team', ['Team A', 'Team B'])
    ->whereIn('position', ['Striker', 'Goalkeeper'])
    ->get();
// "SELECT * FROM players 
// WHERE team IN ('Team A', 'Team B') AND position IN ('Striker', 'Goalkeeper')"

// You can use JSON arrow selectors here too.
QB::table('players')
    ->whereIn('column->keyA->keyB', ['Value 1', 'Value 2'])
    ->get();
```
> [related whereInJson() docs](/lib/Pixie_WPDB/Json_Methods#whereinjson)  


## orWhereIn()

Applies an OR joiner with the previous condition. 

```php
/**
 * @param string|Raw|Closure(NestedCriteria):void  $key  The field key to use to match
 * @param mixed[] $values The collection of values to looks for a match
 * @return QueryBuilderHandler
 */
public function orWhereIn($key, $values): QueryBuilderHandler
```
**Usage**
```php

// Can be applied to multi conditions.
QB::table('players')
    ->whereIn('team', ['Team A', 'Team B'])
    ->orWhereIn('position', ['Striker', 'Goalkeeper'])
    ->get();
// "SELECT * FROM players 
// WHERE team IN ('Team A', 'Team B') OR position IN ('Striker', 'Goalkeeper')"
```


---
# whereNotIn()

Filters all column values that are in a collection of options.

```php
/**
 * @param string|Raw|Closure(NestedCriteria):void  $key  The field key to use to match
 * @param mixed[] $values The collection of values to looks for a match
 * @return QueryBuilderHandler
 */
public function whereNotIn($key, $values): QueryBuilderHandler
```
**Usage**
```php
QB::table('players')
    ->whereNotIn('team', ['Team A', 'Team B'])
    ->get();
// SELECT * FROM players WHERE team NOT IN ('Team A', 'Team B');

// Can be applied to multi conditions.
QB::table('players')
    ->whereNotIn('team', ['Team A', 'Team B'])
    ->whereNotIn('position', ['Striker', 'Goalkeeper'])
    ->get();
// "SELECT * FROM players 
// WHERE team NOT IN ('Team A', 'Team B') AND position NOT IN ('Striker', 'Goalkeeper')"

// You can use JSON arrow selectors here too.
QB::table('players')
    ->whereNotIn('column->keyA->keyB', ['Value 1', 'Value 2'])
    ->get();
```
> [related whereNotInJson() docs](/lib/Pixie_WPDB/Json_Methods#wherenotinjson)  

## orWhereNotIn()

Applies an OR joiner with the previous condition. 

```php
/**
 * @param string|Raw|Closure(NestedCriteria):void  $key  The field key to use to match
 * @param mixed[]|Raw[] $values The collection of values to looks for a match
 * @return QueryBuilderHandler
 */
public function orWhereNotIn($key, $values): QueryBuilderHandler
```
**Usage**
```php

// Can be applied to multi conditions.
QB::table('players')
    ->whereNotIn('team', ['Team A', 'Team B'])
    ->orWhereNotIn('position', ['Striker', 'Goalkeeper'])
    ->get();
// "SELECT * FROM players 
// WHERE team NOT IN ('Team A', 'Team B') OR position NOT IN ('Striker', 'Goalkeeper')"
```


---

# whereBetween()

Filters rows where the defined column/value is between 2 values.

```php
/**
 * @param string|Raw|Closure(NestedCriteria):void  $key  The field key to use to match
 * @param mixed|Raw $valueFrom From value
 * @param mixed|Raw  $valueTo From value
 * @return QueryBuilderHandler
 */
public function whereBetween($key, $valueFrom , $valueTo): QueryBuilderHandler
```
**Usage**
```php
QB::table('players')
    ->whereBetween('goals_scored', 25, 30)
    ->get();
// SELECT * FROM players WHERE goals_scored BETWEEN 25 AND 30;

// Can be applied to multi conditions.
QB::table('players')
    ->whereBetween('goals_scored', 10, 49)
    ->whereBetween('games_played', 5, 40)
    ->get();
// "SELECT * FROM players WHERE goals_scored BETWEEN 10 AND 49 AND games_played BETWEEN 5 AND 40"

// You can use JSON arrow selectors here too.
QB::table('players')
    ->whereBetween('column->keyA->keyB', 10, 49)
    ->get();
```
> [related whereBetweenJson() docs](/lib/Pixie_WPDB/Json_Methods#wherebetweenjson)  
## orWhereBetween()

The same as `whereBetween()` but uses `OR` as the joiner
```php
/**
 * @param string|Raw|Closure(NestedCriteria):void  $key  The field key to use to match
 * @param mixed|Raw $valueFrom From value
 * @param mixed|Raw  $valueTo From value
 * @return QueryBuilderHandler
 */
public function orWhereBetween($key, $valueFrom , $valueTo): QueryBuilderHandler
```
**Usage**
```php
// Can be applied to multi conditions.
QB::table('players')
    ->whereBetween('goals_scored', 10, 49)
    ->orWhereBetween('games_played', 5, 40)
    ->get();
// "SELECT * FROM players WHERE goals_scored BETWEEN 10 AND 49 OR games_played BETWEEN 5 AND 40"
```


---

# whereDate()

Its possible to filter date column (`date`, `datetime`, `unix`) types for matching (full) dates.
```php
/**
 * @param string|Raw        $key      
 * @param string|mixed|null $operator Can be used as value, if 3rd arg not passed
 * @param mixed|null $value
 * @return QueryBuilderHandler
 */
public function whereDate($key, $operator = null, $value = null):QueryBuilderHandler
```
**DB Table**
| id      | title | date | datetime | 
| ----------- | ----------- |----------- | ----------- |
| 1 | 5 Easy Rules Of Tree | 2022-10-10 | 2022-10-10 18:19:03|
| 2 | The Death Of Lard| 2010-10-05 | 2010-10-05 18:19:03|
| 3 | Is Bacon Still Relevant?| 2020-03-10 | 2020-03-10 18:19:03|

**examples**
```php
// Filtering date with a date.
QB::table('foo')->select('id','title')->whereDate('date', '2022-10-10')->first();
// Result { id:1, title:'5 Easy Rules Of Tree' }

// Filtering DateTime with just a date, this works with UNIX format too
QB::table('foo')->select('id','title')->whereDate('datetime', '2010-10-05')->first();
// Result { id:2, title:'The Death Of Lard' }

// Finding all results after a date.
QB::table('foo')->select('id','title')->whereDate('date', '>', '2019-03-12')->get();
// Result [
//    {id: 2, title: 'The Death Of Lard' },
//    {id: 3, title: 'Is Bacon Still Relevant?' },
// ]
```

> JSON Selectors are not currently supported with WHERE DATE functions (including `whereDay()`, `whereMonth()` and `whereYear()`)


---

## whereDay()

It is possible to query a valid date column for any dates with the same day

```php
/**
 * @param string|Raw        $key      
 * @param string|mixed|null $operator Can be used as value, if 3rd arg not passed
 * @param mixed|null $value
 * @return QueryBuilderHandler
 */
public function whereDay($key, $operator = null, $value = null):QueryBuilderHandler
```

**examples**
```php
// Filtering date with a date.
QB::table('foo')->select('id','title')->whereDay('date', '10')->get();
// Result [
//    {id: 1, title: '5 Easy Rules Of Tree' },
//    {id: 3, title: 'Is Bacon Still Relevant?' },
// ]


// Filtering DateTime with just a date, this works with UNIX format too
QB::table('foo')->select('id','title')->whereDay('datetime', '5')->first();
// Result {id:2, title:'The Death Of Lard'}

```


---

## whereMonth()

It is possible to query a valid date column for any dates with the same month

```php
/**
 * @param string|Raw        $key      
 * @param string|mixed|null $operator Can be used as value, if 3rd arg not passed
 * @param mixed|null $value
 * @return QueryBuilderHandler
 */
public function whereMonth($key, $operator = null, $value = null):QueryBuilderHandler
```

**examples**
```php
// Filtering date with a date.
QB::table('foo')->select('id','title')->whereMonth('date', '10')->get();
// Result [
//    {id: 1, title: '5 Easy Rules Of Tree' },
//    {id: 2, title: 'The Death Of Lard' },
// ]


// Filtering DateTime with just a date, this works with UNIX format too
QB::table('foo')->select('id','title')->whereMonth('datetime', '3')->first();
// Result {id: 3, title: 'Is Bacon Still Relevant?' }

```


---

## whereYear()
It is possible to query a valid date column for any dates with the same year

```php
/**
 * @param string|Raw        $key      
 * @param string|mixed|null $operator Can be used as value, if 3rd arg not passed
 * @param mixed|null $value
 * @return QueryBuilderHandler
 */
public function whereYear($key, $operator = null, $value = null):QueryBuilderHandler
```


**examples**
```php
// Filtering date with a date.
QB::table('foo')->select('id','title')->whereYear('date', '!=', '2010')->get();
// Result [
//    {id: 1, title: '5 Easy Rules Of Tree' },
//    {id: 3, title: 'Is Bacon Still Relevant?' },
// ]


// Filtering DateTime with just a date, this works with UNIX format too
QB::table('foo')->select('id','title')->whereYear('datetime', '2022')->first();
// Result {id: 1, title: '5 Easy Rules Of Tree' }


```


---
# when()

It is possible to have an inline `if` or `if/else` as part of a statement declaration.
```php
/**
 * @param bool             $condition
 * @param \Closure         $if
 * @param \Closure|null    $else
 * @return self
 */
public function when(bool $condition, \Closure $if, ?\Closure $else = null): self
```
**example**
```php
# IF expression
QB::table('foo')
    ->where('type', 'free')
    ->when(
        $user->type === 'premium', 
        fn($builder)=> $builder->orWhere('type', 'premium')
    );
// Would only add the orWhere() condition if the user type was premium

# IFELSE expression
QB::table('bar')
    ->select('id', 'bio')
    ->when(
        $foo->showFullName,
        fn($builder) => $builder->select(['fullname' => 'name']),
        fn($builder) => $builder->select(['username' => 'name']),
    )
    ->where('bio', 'like', '%something%')
    ->get();
// Would return either fullname or username as name field based on  $foo->showFullName
```

---

# join()

It is possible to join 2 tables or sub queries using any of the common MYSQL methods. 



```php
 /**
 * @param string|Raw          $table     Table name or expression to join 
 * @param string|Raw|Closure  $key       Column/field of $table to join on
 * @param string|null         $operator  The operation to use (=, !=, <, > etc)
 * @param string|Raw|null     $value     
 * @param string              $type
 *
 * @return QueryBuilderHandler
 */
public function join($table, $key, ?string $operator = null, $value = null, $type = 'inner'): QueryBuilderHandler
```
**examples**

```php
QB::table('reference')
    ->join('other', 'other.reference', '=', 'reference.id')
    ->get();

"SELECT * FROM reference INNER JOIN other ON other.reference = reference.id"

// Multiple tables can be joined.
QB::table('reference')
    ->join('other', 'other.reference', '=', 'reference.id')
    ->join('another', 'another.id', '=', 'reference.id');
    ->get();

"SELECT * FROM reference 
INNER JOIN other ON other.reference = reference.id
INNER JOIN another ON another.id = reference.id"
```

> The parent join() method allows the passing of the $type, so those without helpers can still be used.

```php
QB::table('reference')
    ->join('other', 'other.reference', '=', 'reference.id', 'NATURAL')
    ->get();

"SELECT * FROM reference NATURAL JOIN other ON other.reference = reference.id"
```

> JSON Arrow selectors are allows to be used for both `$key` and `$value` in all join methods.

 ```php
QB::table('reference')
    ->join('other', 'other.json->someKey->value', '=', 'reference.json->id')
    ->get();
```

> You can do joins ON multiple conditions using a [grouped join](/lib/Pixie_WPDB/Sub_and_Nested_Queries#grouped-join)



---


## leftJoin()
As with join, but for `LEFT JOIN`
```php
/**
 * @param string|Raw $table
 * @param string|Raw|Closure $key
 * @param string|null $operator
 * @param mixed $value
 *
 * @return static
 */
public function leftJoin($table, $key, $operator = null, $value = null): self
```
**example**

```php
QB::table('reference')
    ->leftJoin('other', 'other.reference', '=', 'reference.id')
    ->get();

"SELECT * FROM reference LEFT JOIN other ON other.reference = reference.id"
```

> JSON Arrow selectors are allows to be used for both `$key` and `$value` in all join methods.

 ```php
QB::table('reference')
    ->leftJoin('other', 'other.json->someKey->value', '=', 'reference.json->id')
    ->get();
```



---


## rightJoin()
As with join, but for `RIGHT JOIN`
```php
/**
 * @param string|Raw $table
 * @param string|Raw|Closure $key
 * @param string|null $operator
 * @param mixed $value
 *
 * @return static
 */
public function rightJoin($table, $key, $operator = null, $value = null): self
```
**example**

```php
QB::table('reference')
    ->rightJoin('other', 'other.reference', '=', 'reference.id')
    ->get();

"SELECT * FROM reference RIGHT JOIN other ON other.reference = reference.id"
```

> JSON Arrow selectors are allows to be used for both `$key` and `$value` in all join methods.

 ```php
QB::table('reference')
    ->rightJoin('other', 'other.json->someKey->value', '=', 'reference.json->id')
    ->get();
```




---


## outerJoin()
As with join, but for `OUTER JOIN`
```php
/**
 * @param string|Raw $table
 * @param string|Raw|Closure $key
 * @param string|null $operator
 * @param mixed $value
 *
 * @return static
 */
public function outerJoin($table, $key, $operator = null, $value = null): self
```
**example**

```php
QB::table('reference')
    ->outerJoin('other', 'other.reference', '=', 'reference.id')
    ->get();

"SELECT * FROM reference OUTER JOIN other ON other.reference = reference.id"
```

> JSON Arrow selectors are allows to be used for both `$key` and `$value` in all join methods.

 ```php
QB::table('reference')
    ->outerJoin('other', 'other.json->someKey->value', '=', 'reference.json->id')
    ->get();
```


## crossJoin()

Takes the same arguments as [`join()`](#join) and creates a `CROSS JOIN`.

```php
QB::table('foo')
    ->crossJoin('bar', 'bar.id', '=', 'foo.id')
    ->get();
```

## innerJoin()

Takes the same arguments as [`join()`](#join), which is also an `INNER JOIN` by default.

```php
QB::table('foo')
    ->innerJoin('bar', 'bar.id', '=', 'foo.id')
    ->get();
```

## joinUsing()

A shorter way to join when both tables share the same key name.

```php
/**
 * @param string $table The table to join
 * @param string $key   The column used in both tables
 * @param string $type  The join type, INNER by default
 * @return QueryBuilderHandler
 * @throws Exception If the query does not have exactly 1 base table
 */
public function joinUsing(string $table, string $key, string $type = 'INNER'): QueryBuilderHandler
```
**Usage**
```php
QB::table('foo')
    ->joinUsing('bar', 'id')
    ->get();
// SELECT * FROM foo INNER JOIN bar ON bar.id = foo.id
```
> Please use version 0.2.1 or later, earlier versions create an invalid query.

---

# whereColumn()
> _Since v1.0.0_

Compares one column to another. Also has `orWhereColumn()`.

```php
public function whereColumn(string|Raw|array $first, string|Raw|null $operator = null, string|Raw|null $second = null): QueryBuilderHandler
```
**Usage**
```php
QB::table('orders')->whereColumn('price', '>', 'cost');
// SELECT * FROM orders WHERE price > cost

QB::table('orders')->whereColumn([['price', '>', 'cost'], ['sold_by', 'packed_by']]);
// SELECT * FROM orders WHERE (price > cost AND sold_by = packed_by)
```

# whereNotBetween()
> _Since v1.0.0_

Keeps rows where the value is outside of a range. Also has `orWhereNotBetween()`.

```php
public function whereNotBetween(string|Raw $key, mixed $valueFrom, mixed $valueTo): QueryBuilderHandler
```
**Usage**
```php
QB::table('players')->whereNotBetween('goals', 10, 20);
// SELECT * FROM players WHERE goals NOT BETWEEN 10 AND 20
```

# whereLike()
> _Since v1.0.0_

Matches a pattern, where `%` is any text and `_` is any single character. Also has `orWhereLike()`, `whereNotLike()` and `orWhereNotLike()`.

```php
public function whereLike(string|Raw $key, string $value, bool $caseSensitive = false): QueryBuilderHandler
```
**Usage**
```php
QB::table('users')->whereLike('name', 'sam%');
// SELECT * FROM users WHERE name LIKE 'sam%'

QB::table('users')->whereLike('name', 'Sam%', true);
// SELECT * FROM users WHERE name LIKE BINARY 'Sam%'
```
> Use `$wpdb->esc_like()` on text from a user, so any `%` or `_` in it is matched as written.

# whereAny()
> _Since v1.0.0_

Keeps rows where at least one of the columns matches. `whereAll()` needs every column to match. Also has `orWhereAny()` and `orWhereAll()`.

```php
public function whereAny(array $columns, mixed $operator = null, mixed $value = null): QueryBuilderHandler
public function whereAll(array $columns, mixed $operator = null, mixed $value = null): QueryBuilderHandler
```
**Usage**
```php
QB::table('users')->whereAny(['name', 'email'], 'LIKE', '%sam%');
// SELECT * FROM users WHERE (name LIKE '%sam%' OR email LIKE '%sam%')

QB::table('users')->whereAll(['confirmed', 'active'], 1);
// SELECT * FROM users WHERE (confirmed = 1 AND active = 1)
```

# whereFullText()
> _Since v1.0.0_

Searches one or more columns that share a `FULLTEXT` index. Also has `orWhereFullText()`.

```php
public function whereFullText(string|Raw|array $columns, string $search, bool $boolean = false): QueryBuilderHandler
```
**Usage**
```php
QB::table('posts')->whereFullText(['title', 'body'], 'carp fishing');
// SELECT * FROM posts WHERE MATCH (title, body) AGAINST ('carp fishing' IN NATURAL LANGUAGE MODE)

QB::table('posts')->whereFullText('title', '+carp -pike', true);
// SELECT * FROM posts WHERE MATCH (title) AGAINST ('+carp -pike' IN BOOLEAN MODE)
```

# whereTime()
> _Since v1.0.0_

Compares the time part of a column. Also has `orWhereTime()`.

```php
public function whereTime(string|Raw $key, mixed $operator = null, mixed $value = null): QueryBuilderHandler
```
**Usage**
```php
QB::table('visits')->whereTime('started', '>=', '09:00:00');
// SELECT * FROM visits WHERE TIME(started) >= '09:00:00'
```
> `whereDate()`, `whereDay()`, `whereMonth()` and `whereYear()` also have an `or` version: `orWhereDate()`, `orWhereDay()`, `orWhereMonth()` and `orWhereYear()`.

# whereRaw()
> _Since v1.0.0_

Adds a condition written as SQL. Use `%s`, `%d` and `%f` for the values. Also has `orWhereRaw()`.

```php
public function whereRaw(string|Raw $sql, array $bindings = []): QueryBuilderHandler
```
**Usage**
```php
QB::table('orders')->whereRaw('price * quantity > %d', [100]);
// SELECT * FROM orders WHERE price * quantity > 100
```
> Never put a value from a user straight into the SQL, always use a placeholder.

# havingBetween()
> _Since v1.0.0_

Keeps groups where the value is in a range. Also has `orHavingBetween()`.

```php
public function havingBetween(string|Raw $key, mixed $valueFrom, mixed $valueTo): QueryBuilderHandler
```
**Usage**
```php
QB::table('orders')
    ->select(['customer_id', 'SUM(price)' => 'spent'])
    ->groupBy('customer_id')
    ->havingBetween('spent', 50, 100);
// SELECT customer_id, SUM(price) AS spent FROM orders GROUP BY customer_id HAVING spent BETWEEN 50 AND 100
```

## havingNull()
> _Since v1.0.0_

Keeps groups where the value is `NULL`. Also has `orHavingNull()`, `havingNotNull()` and `orHavingNotNull()`.

```php
public function havingNull(string|Raw $key): QueryBuilderHandler
```
**Usage**
```php
QB::table('orders')->select('voucher')->groupBy('voucher')->havingNotNull('voucher');
// SELECT voucher FROM orders GROUP BY voucher HAVING voucher IS NOT NULL
```

## havingRaw()
> _Since v1.0.0_

Adds a `HAVING` condition written as SQL. Also has `orHavingRaw()`.

```php
public function havingRaw(string|Raw $sql, array $bindings = []): QueryBuilderHandler
```
**Usage**
```php
QB::table('orders')->select('customer_id')->groupBy('customer_id')->havingRaw('COUNT(*) > %d', [5]);
// SELECT customer_id FROM orders GROUP BY customer_id HAVING COUNT(*) > 5
```

# latest()
> _Since v1.0.0_

Orders by newest first. `oldest()` orders by oldest first.

```php
public function latest(string|Raw $column = 'created_at'): QueryBuilderHandler
public function oldest(string|Raw $column = 'created_at'): QueryBuilderHandler
```
**Usage**
```php
QB::table('posts')->latest();
// SELECT * FROM posts ORDER BY created_at DESC

QB::table('posts')->oldest('published');
// SELECT * FROM posts ORDER BY published ASC
```

## inRandomOrder()
> _Since v1.0.0_

Orders the rows at random. The same seed gives the same order each time.

```php
public function inRandomOrder(?int $seed = null): QueryBuilderHandler
```
**Usage**
```php
QB::table('quotes')->inRandomOrder()->limit(1);
// SELECT * FROM quotes ORDER BY RAND() ASC LIMIT 1
```

## reorder()
> _Since v1.0.0_

Removes the order, and optionally sets a new one.

```php
public function reorder(string|Raw|null $column = null, string $direction = 'ASC'): QueryBuilderHandler
```
**Usage**
```php
QB::table('posts')->orderBy('title')->reorder('id', 'DESC');
// SELECT * FROM posts ORDER BY id DESC
```

# lockForUpdate()
> _Since v1.0.0_

Stops other transactions reading or changing the selected rows until yours ends. `sharedLock()` lets them read, but not change them.

```php
public function lockForUpdate(): QueryBuilderHandler
public function sharedLock(): QueryBuilderHandler
```
**Usage**
```php
QB::table('stock')->where('id', 1)->lockForUpdate();
// SELECT * FROM stock WHERE id = 1 FOR UPDATE

QB::table('stock')->where('id', 1)->sharedLock();
// SELECT * FROM stock WHERE id = 1 LOCK IN SHARE MODE
```
> These only have an effect inside a [transaction](/lib/Pixie_WPDB/Transactions), and can not be used with a union.

---

# newQuery()

Creates a new, empty query builder using the same connection. A different connection can be passed.

```php
/**
 * @param Connection|null $connection
 * @return QueryBuilderHandler
 */
public function newQuery(?Connection $connection = null): QueryBuilderHandler
```

---

# getQuery()

Returns the query without running it, which is useful for checking the SQL.

```php
/**
 * @param string $type  select, insert, insertignore, replace, delete, update or criteriaonly
 * @param bool|array<mixed, mixed> $dataToBePassed The data for an insert, replace or update
 * @return QueryObject
 */
public function getQuery(string $type = 'select', $dataToBePassed = [])
```
**Usage**
```php
$query = QB::table('foo')->where('id', '=', 1)->getQuery();

$query->getSql();      // The query with placeholders
$query->getBindings(); // The values for the placeholders
$query->getRawSql();   // The query with the values added
```
