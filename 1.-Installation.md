## Prerequisites

This package is developed and tested under version 8.12 of the Laravel Framework. And it will be maintained to be compatible with all versions above this one.

## Installation

To install WorkflowMakr, run the following command:

```
composer require alvarium-digital/workflow-makr
```

## Migrations

WorkflowMakr comes with different models and migrations required for it to work correctly, so you need to run migration:

```
php artisan migrate
```

This command will execute all the migrations provided by the package, this migrations will create several tables prefixed with `workflow_makr_`.

## Configurations

WorkflowMakr provide you with a configuration file to let you customize some of it's options, so to make the configuration file accessible you need to run the following command to publish it into your `config/` folder:

```
php artisan vendor:publish --provider=AlvariumDigital\WorkflowMakr\WorkflowMakrServiceProvider
```

This will publish a file name `workflowmakr.php` into your `config/` folder, you can check it and read the comments avaiable on it for more information.

That's it, enjoy!