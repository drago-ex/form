# Drago Form

Nette forms with typed inputs and fluent attributes (autocomplete, placeholder, read-only), and ready-made
email and password fields.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/drago-ex/form/blob/main/license)
[![PHP version](https://badge.fury.io/ph/drago-ex%2Fform.svg)](https://badge.fury.io/ph/drago-ex%2Fform)
[![Tests](https://github.com/drago-ex/form/actions/workflows/tests.yml/badge.svg)](https://github.com/drago-ex/form/actions/workflows/tests.yml)
[![Coding Style](https://github.com/drago-ex/form/actions/workflows/coding-style.yml/badge.svg)](https://github.com/drago-ex/form/actions/workflows/coding-style.yml)

## Requirements

- PHP >= 8.3, < 9
- Nette Framework
- Composer

## Installation

```bash
composer require drago-ex/form
```

## Forms

```php
$form = new Drago\Form\Forms();

$form->addTextInput('username', 'Username')
     ->setAutocomplete(Drago\Form\Autocomplete::Username)
     ->setPlaceholder('Enter your username');

$form->addIntegerInput('age', 'Age')
     ->setMin(0)
     ->setMax(120);
```

## Inputs

`Drago\Form\Forms` adds `addTextInput()`, `addEmailInput()`, `addPasswordInput()`, `addIntegerInput()`,
`addSlugInput()` and `addTextAreaInput()`; their inputs have the fluent setters `setAutocomplete()` (values of the
`Autocomplete` enum), `setPlaceholder()` and `setReadOnly()`. Standard Nette controls keep working.

`addSlugInput()` is a text input with the `Forms::SlugPattern` rule (lowercase letters, numbers, single hyphens) and at most 255 characters, the length of the slug columns; the constant also fits route masks.

`IntegerInput` is validated as an integer on the server, like Nette's `addInteger()`: an empty value is `null`
and a valid value is converted to `int`. `setMin()` and `setMax()` add server-side rules and render the
`min` and `max` attributes.

`setReadOnly()` only renders the HTML `readonly` attribute; the browser still submits the value and a user can
change it. For values that must not be changed, use `setOmitted()` and keep the value on the server, or
`setDisabled()`.

## ExtraForms

`ExtraForms` extends `Forms` with commonly used preconfigured fields:
- `addPasswordField()` - password input named `password`.
- `addPasswordConfirmationField()` - password confirmation named `verify`, validated against `password`.
- `addEmailField()` - email input named `email` with autocomplete and email validation.
