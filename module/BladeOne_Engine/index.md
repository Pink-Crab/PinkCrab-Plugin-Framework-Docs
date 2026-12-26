{% raw %}
![logo](docs/Perique_BladeOne_Card.png "Perique BladeOne Engine")
# BladeOne_Engine
A BladeOne Engine for the PinkCrab Renderable Interface.

[![Latest Stable Version](https://poser.pugx.org/pinkcrab/bladeone-engine/v)](https://packagist.org/packages/pinkcrab/bladeone-engine)
[![Total Downloads](https://poser.pugx.org/pinkcrab/bladeone-engine/downloads)](https://packagist.org/packages/pinkcrab/bladeone-engine)
[![License](https://poser.pugx.org/pinkcrab/bladeone-engine/license)](https://packagist.org/packages/pinkcrab/bladeone-engine)
[![PHP Version Require](https://poser.pugx.org/pinkcrab/bladeone-engine/require/php)](https://packagist.org/packages/pinkcrab/bladeone-engine)
![GitHub contributors](https://img.shields.io/github/contributors/Pink-Crab/BladeOne_Engine?label=Contributors)
![GitHub issues](https://img.shields.io/github/issues-raw/Pink-Crab/BladeOne_Engine)

[![WP6.9 [PHP8.2-8.4] Tests](https://github.com/Pink-Crab/BladeOne_Engine/actions/workflows/WP_6_9.yaml/badge.svg)](https://github.com/Pink-Crab/BladeOne_Engine/actions/workflows/WP_6_9.yaml)
[![WP7.0 [PHP8.2-8.4] Tests](https://github.com/Pink-Crab/BladeOne_Engine/actions/workflows/WP_7_0.yaml/badge.svg)](https://github.com/Pink-Crab/BladeOne_Engine/actions/workflows/WP_7_0.yaml)
[![WP7.1 [PHP8.2-8.4] Tests](https://github.com/Pink-Crab/BladeOne_Engine/actions/workflows/WP_7_1.yaml/badge.svg)](https://github.com/Pink-Crab/BladeOne_Engine/actions/workflows/WP_7_1.yaml)
[![WP7.2 [PHP8.2-8.4] Tests](https://github.com/Pink-Crab/BladeOne_Engine/actions/workflows/WP_7_2.yaml/badge.svg)](https://github.com/Pink-Crab/BladeOne_Engine/actions/workflows/WP_7_2.yaml)

[![codecov](https://codecov.io/gh/Pink-Crab/BladeOne_Engine/branch/master/graph/badge.svg?token=jYyPg3FOSN)](https://codecov.io/gh/Pink-Crab/BladeOne_Engine)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/Pink-Crab/BladeOne_Engine/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/Pink-Crab/BladeOne_Engine/?branch=master)


> Supports and tested with the PinkCrab Perique Framework versions 2.1.*


## Why? ##
The BladeOne implementation of the Renderable interface, allows the use of Blade within the PinkCrab Framework. 

## Setup ##

````bash 
$ composer require pinkcrab/bladeone-engine
````

Out of the box, you can just include the BladeOne module when you are booting Perique and you will have full access to the BladeOne engine. 

```php
// Bootstrap for Perique follows as normal.. 
$app = ( new App_Factory('path/to/project/root') )
   ->default_setup()
   ->module(BladeOne::class)
   // Rest of setup
   ->boot();
```
By default the following are assumed
* `path/to/project/root/views` as the view path
* `path/wp-content/uploads/blade-cache` as the cache path
* `MODE_AUTO`

## Usage ##

Just like the native PHP_Engine found with Perique, you can inject the View service into any class and use it to render a view. 
   
```php
class Some_Class {
   
      public function __construct( View $view ) {
         $this->view = $view;
      }
   
      public function render_view() {
         return $this->view->render('some.path.view_name', ['data' => 'to pass']);
      }
}
```
The above would render the template `path/to/project/root/views/some/path/view_name.blade.php` with access to $data in the view which would be `to pass`.

```blade
<p>{{ $data }}</p>
```
Would render as
```html
<p>to pass</p>
```

It is fully possible to make use of the template inheritance and other blade features. 
```blade
<div class="wrap">
   @include('partials.header')
   @yield('content')
   @include('partials.footer')
</div>
```

```blade
@extends('layouts.default')
@section('content')
   Some content
@stop

```

## Configuring BladeOne ##

As with all other modules, BladeOne can be configured by passing a `\Closure` as the 2nd argument to the `module()` method. 

```php
// Bootstrap for Perique follows as normal..
$app = ( new App_Factory('path/to/project/root') )
   ->default_setup()
   ->module(BladeOne::class, function( BladeOne $blade ) {
      // Module config.
      $blade
         ->template_path('path/to/custom/views')
         ->compiled_path('path/to/custom/cache'); // Fluent API for chaining.
      
      // Set the rendering mode.
      $blade->mode(  PinkCrab_BladeOne::MODE_DEBUG );

      // Set the comment mode.
      $blade->comment_mode( PinkCrab_BladeOne::COMMENT_RAW );

      // BladeOne_Engine config.
      $blade->config( function( BladeOne_Engine $engine  {
         // See all methods below.
         $engine
            ->set_compiled_extension('.php')
            ->directive('test', fn($e) =>'test'); // Fluent API for chaining.
         
         $engine->allow_pipe( false ); 
      });

      // Ensure you return the instance.
      return $blade;
   })
   // Rest of setup
   ->boot();
```

<details markdown="1">
  <summary>Compact BladeOne Config</summary>
  <p>It is possible to do the Module config in a much more concise fashion, using the fluent API and PHP Arrow functions</p>

```php
$app = ( new App_Factory('path/to/project/root') )
   ->default_setup()
   ->module(BladeOne::class, fn( BladeOne $blade ) => $blade
      ->template_path('path/to/custom/views')
      ->compiled_path('path/to/custom/cache')
      ->mode(  PinkCrab_BladeOne::MODE_DEBUG )
      ->comment_mode( PinkCrab_BladeOne::COMMENT_RAW )
      ->config( fn( BladeOne_Engine $engine ) => $engine
         ->set_compiled_extension('.php')
         ->directive('test', fn($e) =>'test')
         ->allow_pipe( false )
      )
   )
->boot();
```

You can also hold the config in its own class and use that.

```php
/** Some Class */
class BladeOneConfig {
   public function __invoke( BladeOne $blade ): BladeOne {
      return $blade
         // The setup.
   }
}

$app = ( new App_Factory('path/to/project/root') )
   ->default_setup()
   ->module(BladeOne::class, new BladeOneConfig() )
   ->boot();
```
</details>

## BladeOne_Module Config

You can call the following methods on the BladeOne Module to configure the BladeOne Module.
* [template_path](/module/BladeOne_Engine/docs/BladeOne-Module#public-function-template_path-string-template_path-)
* [compiled_path](/module/BladeOne_Engine/docs/BladeOne-Module#public-function-compiled_path-string-compiled_path-)
* [mode](/module/BladeOne_Engine/docs/BladeOne-Module#public-function-mode-int-mode-)
* [comment_mode](/module/BladeOne_Engine/docs/BladeOne-Module#public-function-comment_mode-int-mode)
* [config](/module/BladeOne_Engine/docs/BladeOne-Module#public-function-configcallable-config)

## BladeOne_Engine Config

You can call the following methods on the BladeOne_Engine to configure the BladeOne_Engine.
* [allow_pipe](/module/BladeOne_Engine/docs/BladeOne-Engine#public-function-allow_pipe-bool-bool--true-)
* [directive](/module/BladeOne_Engine/docs/BladeOne-Engine#public-function-directive-string-name-callable-handler-)
* [directive_rt](/module/BladeOne_Engine/docs/BladeOne-Engine#public-function-directive_rt-string-name-callable-handler)
* [add_include](/module/BladeOne_Engine/docs/BladeOne-Engine#public-function-add_include-view-alias--null-)
* [add_class_alias](/module/BladeOne_Engine/docs/BladeOne-Engine#public-function-add_alias_classes-alias_name-class_with_namespace-)
* [share](/module/BladeOne_Engine/docs/BladeOne-Engine#public-function-share-stringarray-var_name-value--null-)
* [set_file_extension](/module/BladeOne_Engine/docs/BladeOne-Engine#public-function-set_file_extension-string-file_extension-)
* [set_compiled_extension](/module/BladeOne_Engine/docs/BladeOne-Engine#public-function-set_compiled_extension-string-file_extension-)
* [set_esc_function](/module/BladeOne_Engine/docs/BladeOne-Engine#public-function-set_esc_function-callable-esc-)

## Blade Templating

Most Blade features are present, to see the full docs please visit the [EFTEC/BladeOne wiki](https://github.com/EFTEC/BladeOne/wiki)

* Echo data [escaped](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#echo-string-escaped) or [unescaped](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#echo-string-unescaped)
* [Call PHP Function](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#calling-php-functions)
* [Running PHP Block](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#running-php-blocks)
* *Conditionals*
  * [if, elseif, else](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#if-statements)
  * [switch](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#switch-statements)
* *Loops*
  * [for](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#for-loops)
  * [foreach](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#foreach-loops)  
  * [forelse](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#forelse-loops)
  * [while](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#while-loops)
* [include](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#include)
* [form](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#form)
* [auth](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#auth)
* [permissions](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#permissions)


## Included Components

Out of the box PinkCrab_BladeOne comes with the BladeOneHTML trait added, giving access all HTML components.
* [BladeOneHTML](https://github.com/EFTEC/BladeOneHtml)
* [viewModel](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#view-model)
* [viewComponent](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#component)
* [nonce](/module/BladeOne_Engine/docs/Bladeone-Template-Useage#nonce)

---

## Magic Call Methods ##

The BladeOne class has a large selection of Static and regular methods, these can all be accessed from BladeOne_Engine. These can be called as follows.
```php
// None static
$this->view->engine()->some_method($data);

// As static 
BladeOne_Engine::some_method($data);
```

The can also be called in templates.
```php
{$this->some_method($data)}

// Or
{BladeOne_Engine::some_method($data)}
```

> For the complete list of methods, please visit https://github.com/EFTEC/BladeOne/wiki/Methods-of-the-class


## Static Access ##
```php 
// Using the App's View method to access none static methods on the fly.
App::view()->engine()->some_method($data);
```
> calling `engine()` on view, will return the underlying rendering engine used, in this case  `PinkCrab_BladeOne`. 

> Of course you can set the engine it self as a global variable using `$provider->share('view_helper', [App::view(), 'engine'])`. Then you can use `{$view_helper->some_method(\$data)}` in your view.

***

## Extending 

It is possible to extend BladeOne via other plugins, if you would like to add additional functionality by adding custom directives, or adding additional methods to the BladeOne_Engine class. You can do this by using the `PinkCrab_BladeOne::SETUP_CONFIG` action and add any additional configs such as directives.

```php
add_action( PinkCrab_BladeOne::SETUP_CONFIG, function( PinkCrab_BladeOne $engine ) {
    $engine->directive( 'my_directive', function( $expression ) {
        return "<?php echo 'Hello World'; ?>";
    } );
} );
```

## Dependencies ##
* [BladeOne V4](https://github.com/EFTEC/BladeOne)
* [BladeOne HTML V2](https://github.com/eftec/BladeOneHtml)

## Requires ##
* [PinkCrab Perique Framework V2.1 and above.](https://github.com/Pink-Crab/Perqiue-Framework)
* PHP8.2+

## License ##

### MIT License ###
http://www.opensource.org/licenses/mit-license.html  

## Previous Perique Support ##

* For support of all versions before Perique V2, please use the [BladeOne_Provider](https://github.com/Pink-Crab/Perique-BladeOne-Provider)

## Change Log ##
* 2.1.2 - Minimum PHP version is now 8.2. Tested against WP 6.9, 7.0, 7.1 & 7.2.
* 2.1.1 - Updated dev dependencies.
* 2.1.0 - Updated to support Perique V2.1.x
-- Please note version number jumped to match rest of Perique Framework --
* 1.1.0 - Provides BladeOne 4.12+ and BladeOneHTML 2.4+. With comment mode support.
* 1.0.1 - Last version to support pre 4.12 BladeOne (will be the last)
* 1.0.0 - Migrated over from the Perique V2 Prep branch of BladeOne_Provider.
  * New Features
  * Auth and Permissions now hooked up and based on the current user.
  * Perique V2 Module structure.
  * WP Nonce support.
{% endraw %}
