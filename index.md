---
title: Perique Core
---

![logo](assets/cards/Perique_Card.jpg "PinkCrab Perique Plugin Framework")

# Perique Framework 

The Perique Framework offers a highly extendable platform for building WordPress Plugins and themes in a MVC inspired style. At its heart the base of Perique is a lightweight system that allows developers to build their Plugins with the use of Composer Packages with the power of Dependency Injection and an internal registration process which removes the need for hook files and less than ideal static **Plugin::init()** methods.

## Core Components

At its heart the Perique Framework offers a DI Container, Hook Loader, Custom class loader, View and Config. These can be used be custom plugins in any style or structure you wish.

* **[DI Container](core/DI)**
* **[Hook Loader](lib/Hook_Loader)**
* **[Modules & Registration Process](core/Registration)**
* **[View](core/App/view)**
* **[App Config](core/App/app_config)**

## Setup 

To create a Perique Application, you need to use composer to install the core package. 

```bash
$ composer require pinkcrab/perique-framework-core
```

[Read the full setup instructions here](core/App/setup)

## Configuration

The core Application can take 3 configuration arrays. You can define these as you wish, either directly in your plugin.php file or by using external files. Throughout these docs we will be using example of using external files held in `config/{file}.php` but you are free to do this however works for you.

[Read configuration guide here](core/App/setup)

## Extendability

While out of the box Perique comes with DICE for Dependency Injection and a basic PHP View Engine, these can replaced to make use of Blade, Mustache, Pimple or any other packages. We make use of various Interfaces throughout the Framework, so its just a case of writing a bridge to use any implementation you wish. 



[Find out more about writing a custom render engine](core/App/view#custom-render-engines)

On top of these low level changes, Perique makes use of custom **Registration_Middleware**, allowing you to hook in the initial class loader and run additional processes. Out of the box we include the **Hookable** interface which allows for the creation of controllers, but we also offer additional Modules and its easy to create your own implementations too.

[Read more about the Registration process](core/Registration/) and [extending it with Modules and Registration Middleware](core/Registration/Modules).

As this is WordPress we are working with, we have a number of hooks (Actions and Filters) which are fired during the initialisation process. This allows you to create a **CORE** application which other plugins can hook into.

[See all of the hooks we use](core/App/hooks).

## Dependencies

The Core of Perique is very slim and makes use of a few dependencies either our own or from other developers. For the sake of completeness these Dependencies are documented here.

* **Hook_Loader** - The primary loader used to registering all Actions and Filters throughout the framework ([Read more](lib/Hook_Loader))
* **DICE** - An externally developed, light weight Dependency Injection Container created by [Tom Butler](https://r.je/dice). ([Read more](core/DI/)) ([DICE GitHub](https://github.com/Level-2/Dice))
* **PSR11 (Container)** - The PHP-FIG interface for Containers, we use this as a base to our own DI_Container interface ([Read More](https://www.php-fig.org/psr/psr-11/))
* **[Collection](lib/Collection/)** - A class based Collection for making working with arrays/lists cleaner. Comes with the ability to create simple typed collections. This is not installed with Perique.

## Modules 

While you can extend Perique to do anything you need, we also have a collection of Modules created to give access commonly used functionality. In the years we have been using Perique (and predecessors), these are modules we have used over and over. In previous versions, these modules were a part of the core package.

* **Registerables** - This small module gives access easy to create, object based implementations for Post_Types, Taxonomies, Meta and Meta Boxes. ([Read more](module/Registerables/))
* **Ajax** Ajax calls are an integral part of most Wordpress projects and can be verbose to create every time. This module allows you to create simple and PSR7 compliant Ajax calls using WP_Ajax ([Read more](module/Ajax/))
* **BladeOne** - Out of the box we only offer a basic PHP based view engine, but this module allows the use of Blade via the BladeOne package, along with its BladeOne HTML module included. ([Read more](module/BladeOne_Engine/))
* **Hook_Subscriber** - Sometimes creating entire Controllers is a bit excessive, especially if you only want to trigger on a single action. The Hook_Subscriber modules allows you to create single subscribers with the ability to delay the registration of callbacks to specific actions. ([Read more](module/Hook_Subscriber/))
* **Admin_Menu** - This small module allows for the creation of OOP menu pages and groups. With ease of enqueueing and triggering pre-load actions. Can be used with BladeOne to create Blade driven templates. ([Read more](module/Menu_Page/))

[See all of the modules](module/) and [the libraries they use](lib/).

## PinkCrab

Perique is developed and maintained by [PinkCrab](https://pinkcrab.co.uk).

## License 

MIT License
[http://www.opensource.org/licenses/mit-license.html](http://www.opensource.org/licenses/mit-license.html)