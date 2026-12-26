# PinkCrab Form Components

A Perique framework library for rendering form fields as View Components. Build forms with a fluent PHP API, automatic HTML rendering, built-in sanitization and validation.

---

## Installation

```bash
composer require pinkcrab/form-components
```

Register the module in your Perique bootstrap:

```php
use PinkCrab\Form_Components\Module\Form_Components;

( new App_Factory() )
    ->default_setup()
    ->module( Form_Components::class )
    ->boot();
```

---

## Quick Start

Render a field in any Perique view template:

```php
use PinkCrab\Form_Components\Component\Field\Input_Component;
use PinkCrab\Form_Components\Element\Field\Input\Text;

$this->component( new Input_Component(
    Text::make( 'username' )
        ->label( 'Username' )
        ->placeholder( 'Enter your username' )
        ->required( true )
) );
```

Or use the `Make` helper for a more concise syntax:

```php
use PinkCrab\Form_Components\Util\Make;

$this->component( Make::text( 'username', fn( $f ) => $f
    ->label( 'Username' )
    ->placeholder( 'Enter your username' )
    ->required( true )
) );
```

---

## Field Types

### Text Inputs

| Field | Description |
|-------|-------------|
| [Text](/module/Form_Components/docs/fields/text) | Standard text input |
| [Email](/module/Form_Components/docs/fields/email) | Email with browser validation |
| [Password](/module/Form_Components/docs/fields/password) | Masked password input |
| [Search](/module/Form_Components/docs/fields/search) | Search input |
| [Tel](/module/Form_Components/docs/fields/tel) | Telephone number |
| [URL](/module/Form_Components/docs/fields/url) | URL with browser validation |

### Numeric Inputs

| Field | Description |
|-------|-------------|
| [Number](/module/Form_Components/docs/fields/number) | Numeric input with spinners |
| [Range](/module/Form_Components/docs/fields/range) | Slider control |

### Date & Time Inputs

| Field | Description |
|-------|-------------|
| [Date](/module/Form_Components/docs/fields/date) | Date picker |
| [Time](/module/Form_Components/docs/fields/time) | Time picker |
| [Datetime](/module/Form_Components/docs/fields/datetime) | Combined date and time |
| [Month](/module/Form_Components/docs/fields/month) | Month and year picker |
| [Week](/module/Form_Components/docs/fields/week) | Week picker |

### Special Inputs

| Field | Description |
|-------|-------------|
| [Color](/module/Form_Components/docs/fields/color) | Colour picker |
| [File](/module/Form_Components/docs/fields/file) | File upload |
| [Hidden](/module/Form_Components/docs/fields/hidden) | Hidden value field |
| [Checkbox](/module/Form_Components/docs/fields/checkbox) | Single checkbox |
| [Radio](/module/Form_Components/docs/fields/radio) | Single radio button |

### Selection Groups

| Field | Description |
|-------|-------------|
| [Select](/module/Form_Components/docs/fields/select) | Dropdown / multi-select |
| [Checkbox Group](/module/Form_Components/docs/fields/checkbox-group) | Multiple checkboxes |
| [Radio Group](/module/Form_Components/docs/fields/radio-group) | Multiple radio buttons |

### Other Elements

| Element | Description |
|---------|-------------|
| [Textarea](/module/Form_Components/docs/fields/textarea) | Multi-line text |
| [Button](/module/Form_Components/docs/fields/button) | Button element |

### Structural Elements

| Element | Description |
|---------|-------------|
| [Form](/module/Form_Components/docs/fields/form) | Form wrapper with method, action, nonce |
| [Fieldset](/module/Form_Components/docs/fields/fieldset) | Fieldset with optional legend |

---

## Architecture

- [Make Utility](https://github.com/Pink-Crab/Perique-Form-Components/blob/master/src/Util/Make.php) - Factory helper for one-line field creation
- [Style System](https://github.com/Pink-Crab/Perique-Form-Components/blob/master/src/Style/Style.php) - Customising CSS classes
- [Sanitization](https://github.com/Pink-Crab/Perique-Form-Components/blob/master/src/Util/Sanitize.php) - Built-in sanitizers
- [Components](https://github.com/Pink-Crab/Perique-Form-Components/blob/master/src/Component/Component_Factory.php) - How elements become renderable components
