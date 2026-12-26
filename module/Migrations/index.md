![logo](./Perique%20Migrations%20Card.jpg "PinkCrab Perique Migrations")


# Perique - Migrations

A wrapper around various PinkCrab libraries which make it easier to run DB migrations from a plugin created using the Perique Framework.

[![Latest Stable Version](https://poser.pugx.org/pinkcrab/perique-migration/v)](https://packagist.org/packages/pinkcrab/perique-migration) [![Total Downloads](https://poser.pugx.org/pinkcrab/perique-migration/downloads)](https://packagist.org/packages/pinkcrab/perique-migration) [![Latest Unstable Version](https://poser.pugx.org/pinkcrab/perique-migration/v/unstable)](https://packagist.org/packages/pinkcrab/perique-migration) [![License](https://poser.pugx.org/pinkcrab/perique-migration/license)](https://packagist.org/packages/pinkcrab/perique-migration) [![PHP Version Require](https://poser.pugx.org/pinkcrab/perique-migration/require/php)](https://packagist.org/packages/pinkcrab/perique-migration)
![GitHub contributors](https://img.shields.io/github/contributors/Pink-Crab/Perique_Migrations?label=Contributors)
![GitHub issues](https://img.shields.io/github/issues-raw/Pink-Crab/Perique_Migrations)
[![WordPress 6.9 Test Suite [PHP8.2-8.4]](https://github.com/Pink-Crab/Perique_Migrations/actions/workflows/WP_6_9.yaml/badge.svg)](https://github.com/Pink-Crab/Perique_Migrations/actions/workflows/WP_6_9.yaml)
[![WordPress 7.0 Test Suite [PHP8.2-8.4]](https://github.com/Pink-Crab/Perique_Migrations/actions/workflows/WP_7_0.yaml/badge.svg)](https://github.com/Pink-Crab/Perique_Migrations/actions/workflows/WP_7_0.yaml)
[![WordPress 7.1 Test Suite [PHP8.2-8.4]](https://github.com/Pink-Crab/Perique_Migrations/actions/workflows/WP_7_1.yaml/badge.svg)](https://github.com/Pink-Crab/Perique_Migrations/actions/workflows/WP_7_1.yaml)
[![WordPress 7.2 Test Suite [PHP8.2-8.4]](https://github.com/Pink-Crab/Perique_Migrations/actions/workflows/WP_7_2.yaml/badge.svg)](https://github.com/Pink-Crab/Perique_Migrations/actions/workflows/WP_7_2.yaml)
[![codecov](https://codecov.io/gh/Pink-Crab/Perique_Migrations/graph/badge.svg?token=qX54fl03dY)](https://codecov.io/gh/Pink-Crab/Perique_Migrations)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/Pink-Crab/Perique_Migrations/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/Pink-Crab/Perique_Migrations/?branch=master)


****

# Why?

There already exists a WPDB Migrations system written by PinkCrab for use in any WordPress plugin or even theme. However working this into Perique required building  a small little isolated workflow due to the nature of how the Perique Registration Process works and how WordPress handles plugin events such as Activation, Deactivation and Uninstalling.

So to make it more seamless adding Database Migrations to Perique, we have created this library to help.

## Depends on 

As mentioned this library acts more of a bridge for the following packages.

* [WPDB Migrations](https://github.com/Pink-Crab/WP_DB_Migration)
* [WPDB Table Builder](https://github.com/Pink-Crab/WPDB-Table-Builder)
* [Perique Plugin Life Cycle](https://github.com/Pink-Crab/Perique_Plugin_Life_Cycle)

****

# Setup

```bash
$ composer require pinkcrab/perique-migration
```

### Creation of Migrations

To create database migrations, the `Migration` abstract class must be extended.

> [Full Migration model references below](#migration-model)
> [Example Plugin](https://github.com/gin0115/Perique_Migrations_Example)

```php
class Acme_Migration extends Migration {
    
    /**
     * Returns the name of the table.
     *
     * @required
     * @return string Table name
     */
    protected function table_name(): string {
        return 'acme_migration_sample_table';
    }

    /**
     * Defines the schema for the migration.
     *
     * @param Schema $schema_config
     * @return void
     */
    public function schema( Schema $schema_config ): void {
        $schema_config->column( 'id' )
            ->unsigned_int( 11 )
            ->auto_increment();
    
        $schema_config->column( 'user_ref' )
            ->text( 11 );
    
        $schema_config->column( 'thingy_ref' )
            ->int( 11 );
    
        $schema_config->index( 'id' )
            ->primary();
    }

    /**
     * Defines the data to be seeded.
     *
     * @param array<string, mixed> $seeds
     * @return array<string, mixed>
     */
    public function seed( array $seeds ): array {
        return [
            [
                'user_ref'   => 'ghjuyitjkuiy'
                'thingy_ref' => 1325546
            ],
            [
                'user_ref'   => 'eouroipewrjhiowe'
                'thingy_ref' => 897456
            ]
        ];
    }
}
```

> Example of table using [Perique App Config](https://perique.info/core/App/app_config) for table names.

```php
class Use_Dependency_Migration extends Migration {
    protected $config;
    public function __construct( App_Config $config ) {
        $this->config = $config;
    }
    protected function table_name(): string {
        return $this->config->db_tables('from_app_config');
    }    
}
```

### Create the Migrations service

The Perique Migrations Module requires the Plugin Life Cycle to be added to the Perique App. This is to ensure that the migrations are run at the correct time.

```php
// @file plugin.php

// Boot the app as normal and create an instance of Plugin_State_Controller
$app = (new App_Factory())
    // setup the app as normal
    ->default_setup()

    // Ensure Plugin Life Cycle is added
    ->module(Perique_Plugin_Life_Cycle::class)
    
    // Add the Migrations module
    ->module(
        Perique_Migrations::class,
        function( Perique_Migrations $module ) {
            
            // Optional key
            $module->set_migration_log_key( 'acme_plugin_migrations' )
            
            // Add you migrations
            $module->add_migration(Acme_Migration::class)
            $module->add_migration(Some_Migration_With_Dependencies::class);
        }
    )   
    ->boot();
```

### Running migrations from a mu-plugin

Must-use plugins are never activated, so WordPress never fires the activation hook and the migrations above would never run. Call `migrate_on_version_change()` and the module runs them itself whenever the version changes.

```php
// @file mu-plugins/acme/acme.php

$app = (new App_Factory())
    ->default_setup()
    ->module(
        Perique_Migrations::class,
        function( Perique_Migrations $module ) {
            $module->set_migration_log_key( 'acme_migrations' );
            $module->add_migration( Acme_Migration::class );

            // Uses the version set in App_Config.
            $module->migrate_on_version_change();

            // Or pass your own.
            // $module->migrate_on_version_change( ACME_VERSION );
        }
    )
    ->boot();
```

* When the version differs from the one last stored, the tables are created or updated, `up()` is called on every migration and any unseeded tables are seeded. This is the same work as activation.
* The version is then stored in the option `{migration_log_key}_version`. It is autoloaded, so a normal page load costs a comparison and no extra query.
* To run the migrations again, change the version. A schema change with no version change is not picked up.
* Only one request runs the migrations. Others arriving at the same moment carry on without running them.
* If a migration throws, the version is not stored and the migrations are tried again on the next request.
* Nothing runs while WordPress itself is being installed.
* There is no deactivation or uninstall for a mu-plugin, so `drop_on_deactivation()`, `drop_on_uninstall()` and `down()` are never triggered this way.
* It also works in a normal plugin, for running migrations on update as well as on activation. The Plugin Life Cycle module is only needed if you want the activation, deactivation and uninstall events.

## Migration Model

> All models must extend from the ( `abstract` ) `PinkCrab\Perique\Migration\Migration` class

```php
class DI_Migration extends Migration {

    /** Services used */
    protected Some_Service $some_service;
    protected App_Config $config;

    /** These would be injected automatically via Perique DI */
    public function __construct(Some_Service $some_service, App_Config $config){
        $this->some_service = $some_service;
        $this->config = $config;
    }

    /** Gets the table name from the App_Config (Perique Config) */
    protected function table_name(): string {
        return $this->config->db_tables('from_app_config');
    }  

    /**Defines the schema for the migration. */
    public function schema( Schema $schema_config ): void {
        $schema_config->column( 'id' )->unsigned_int( 11 )->auto_increment();
        $schema_config->index( 'id' )->primary();    
        $schema_config->column( 'user_ref' )->text( 11 );
        $schema_config->column( 'thingy_ref' )->int( 11 );
    }

    /**
     * Defines the data to be seeded. */
    public function seed( array $seeds ): array {
        return $this->some_service->seed_data();
    }

    /** Is this table dropped on deactivation (Defaults to false). */
    public function drop_on_deactivation(): bool {
        return false;
    }

    /** Drop table on uninstall. (Defaults to false). */
    public function drop_on_uninstall(): bool {
        return true;
    }

    /** Should this migration be seeded on activation. (Defaults to true). */
    public function seed_on_inital_activation(): bool {
        return true;
    }  
}
```
## Methods
***

> ### __construct(...$deps)
> @param mixed ...$deps Injected via the DI Container

You can inject any dependencies you need, so long as they either be inferred by the Type or has the rules define in the DI Rules. [See the di container docs for more details](https://perique.info/core/DI/)

***
> ### table_name(): string  
> @return string  
> @required method

This should return the final name for the table. This can be defined as a string literal or via an injected dependency (such as ['App_Config'](https://perique.info/core/App/app_config))

```php
/**
 * Returns the table name from the apps config.
 *
 * @return string
 */
protected function table_name(): string {
    return $this->config->db_tables('from_app_config');
}  
```

***
> ### schema( Schema $schema_config ): void
> @param PinkCrab\Table_Builder\Schema $schema  
> @return null
> @required method

This allows for the definition of the tables schema. Please see the [WPDB Migration](https://github.com/Pink-Crab/WP_DB_Migration) and [WPDB Table Builder](https://github.com/Pink-Crab/WPDB-Table-Builder) libraries for more details

```php
/**
 * Defines the schema for the migration.
 *
 * @param Schema $schema
 * @return void
 */
public function schema( Schema $schema ): void{
    $schema->column('id')->unsigned_int(12)->auto_increment();
    // Define rest of schema
}
```

***
> ### seed( array $seeds ): array
> @param array<int, array<string, mixed>> $seeds  
> @return array<int, array<string, mixed>>

Returns the data used to populate the table with. Should be returned as an array or arrays with matching column (key) and value pairs.

```php
/**
 * Defines the schema for the migration.
 *
 * @param array<int, array<string, mixed>> $seeds  
 * @return array<int, array<string, mixed>>
 */
public function seed( array $seeds ): array {
    return [
        ['columnA' => 'value1', 'columnB' => 1.11],
        ['columnA' => 'value2', 'columnB' => 2.22],
    ];
}
```

***
> ### drop_on_deactivation(): bool
> @return bool

Depending on the return value, the table can be dropped on deactivation. Defaults to `FALSE`

```php
/**
 * Is this table dropped on deactivation (Defaults to false)
 * @return bool
 */
public function drop_on_deactivation(): bool {
    return true;
}
```

***
> ### drop_on_uninstall(): bool
> @return bool

Depending on the return value, the table can be dropped on uninstall. Defaults to `FALSE`

```php
/**
 * Is this table dropped on uninstall (Defaults to false)
 * @return bool
 */
public function drop_on_uninstall(): bool {
    return true;
}
```

***
> ### seed_on_inital_activation(): bool
> @return bool

Depending on the return value, will populate tables with defined seeded data Defaults to `TRUE`

> Tables are only seeded once, even in the event of a later update.

```php
/**
 * Should this migration be seeded on activation. (Defaults to true)
 * @return bool
 */
public function seed_on_inital_activation(): bool {
    return true;
}
```

***
> ### up(): void
> @return void

Lifecycle hook fired on every activation, **after** the table has been upserted and **before** any seed data is inserted. Default implementation is a no-op — override it when you need to run custom SQL (for example an `ALTER` to add a column introduced by a newer plugin version) or any other post-upsert work.

> Because `up()` fires on **every** activation rather than just first install, implementations MUST be idempotent. Guard your work so running it twice has no effect.

The canonical use case is shipping a new Migration class in a later plugin version whose job is to evolve a table owned by an earlier migration:

```php
class Add_Email_To_Users_Migration extends Migration {

    protected function table_name(): string {
        return 'my_users'; // same table as the original migration
    }

    public function schema( Schema $schema_config ): void {
        // No-op schema: the original migration already defines the table.
    }

    public function up(): void {
        global $wpdb;

        // Idempotency guard: only add the column if it's not there yet.
        $has_email = $wpdb->get_var( $wpdb->prepare(
            'SELECT COUNT(*) FROM information_schema.COLUMNS
             WHERE TABLE_SCHEMA = %s AND TABLE_NAME = %s AND COLUMN_NAME = %s',
            DB_NAME, 'my_users', 'email'
        ) );

        if ( (int) $has_email === 0 ) {
            $wpdb->query( 'ALTER TABLE my_users ADD COLUMN email VARCHAR(255) NULL' );
        }
    }
}
```

***
> ### down(): void
> @return void

Lifecycle hook fired just **before** the migration's table is dropped by the Deactivation or Uninstall event handlers. Only called for migrations that are actually being dropped — i.e. `drop_on_deactivation()` or `drop_on_uninstall()` returned `TRUE`. Migrations that stay in place do not have `down()` called. Default implementation is a no-op — override it to perform custom teardown (export rows elsewhere, emit an audit hook, etc.) while the table still exists.

```php
public function down(): void {
    // Called right before the table is dropped.
    // Use this for last-chance teardown while the table is still readable.
}
```

## Change Log
* 2.1.3 - Minimum PHP version is now 8.2. Tested against WP 6.9, 7.0, 7.1 & 7.2.
* 2.1.2 - Add `migrate_on_version_change()` to run migrations when the version changes, for mu-plugins which are never activated. Add `up()` and `down()` lifecycle hooks on `Migration` for post-upsert work and pre-drop teardown. Uninstall cleanup now wraps drop + log removal in try/finally so a stale migration log can't outlive a failed drop.
* 2.1.1 - Updated dev dependencies. Migration_Exception now surfaces the underlying DI failure reason (closes #32).
* 2.1.0 - Update dependencies to support Perique V2.1
* 2.0.0 - Support for Perique V2.*
* 1.0.0 - Initial Release (Supports Perique V1.2-1.4)
* 0.1.1 - Update dependencies and GH Action pipelines.
* 0.1.0 - Docs added, sample project created.
* 0.1.0-rc2 - Now uses [Perique Plugin Life Cycle 0.2](https://github.com/Pink-Crab/Perique_Plugin_Life_Cycle) and removes unneeded files when used as a lib via gitattributes
* 0.1.0-rc1 Inital BETA release.
