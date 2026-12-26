# Memoize
Simple trait for adding a Memoize object cache to your class


![alt text](https://img.shields.io/badge/Current_Version-1.0.2-green.svg?style=flat " ") 
[![Open Source Love](https://badges.frapsoft.com/os/mit/mit.svg?v=102)](https://github.com/ellerbrock/open-source-badge/)
[![Tests [PHP8.2-8.4]](https://github.com/Pink-Crab/Memoize/actions/workflows/php.yaml/badge.svg)](https://github.com/Pink-Crab/Memoize/actions/workflows/php.yaml)


## Version ##
**Release 1.0.2**

## Why? ##
Adds an internal cache with a memoize interface. Creates a cache of results based on a hash of the arguments used for the call.

## Setup ##

````bash 
$ composer require pinkcrab/memoize-trait
````

````php
use PinkCrab\Memoize\Memoizable;

class CategoryRepository {

    /**
     * Gives access to the Memoize cache
     */
    use Memoizable;

    /** 
     * Will call the database on the first call.
     * Creates a cache based on the hash of $id & $parent (concatinated)
     */
    public function getCategory($id, $parent): ?CategoryTerm {
        return $this->memoize(
            $this->generateHash($id, $parent),
            function () use ($id, $parent): ?CategoryTerm {
                return $this->slowDataSource->someExpensiveQuery($id, $parent);
            }
        );
    }
}
````
All the methods are protected and are not intended as part of an object's interface.

## Methods

### memoize\( string $hash, callable $fetch \): mixed

The hash value should be unique and repeatable/pure, based on the parameters. You can use the built in generateHash\(...$parts\). The callable passed, should carry out your operation, before the result is returned, it is passed to the internal cache.

```php
public function doExpensiveCall($param1, $param2): Result 
{
    return $this->memoize(
        // Generate Hash
        $this->generateHash($param1, $param2),
        // The fetch/call callable.
        function() use ($param1, $param2) : Result {
            return $this->service
                ->expensiveCall($param1, $param2);
        }
    );
}
```

### generateHash\(...$parts\): string

Allows the passing of any number of serializable variables and being returned a repeatable hash. This only uses MD5 under the hood, you can create a custom hash generator

> The cache is shared by every object of the class using the trait. If more than one method uses it, include the method's name in the hash, else methods called with the same values will return each other's results.

```php
$this->generateHash(__METHOD__, $param1, $param2);
```

### flushMemoize\(\): void

Clears the internal cache array.

## Dependencies ##
* PHP 8.2+

## License ##

### MIT License ###
http://www.opensource.org/licenses/mit-license.html  

## Change Log ##
* 1.0.2 - Minimum PHP is now 8.2. PHPStan now knows the type `memoize()` returns. Updated the dev dependencies, tests and docs.
