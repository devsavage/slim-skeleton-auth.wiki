This page will walk you through setting up the commands to generate the necessary files.  
***


## Command Setup
After requiring this project with Composer, you will need to add two commands to your base project's Kernel class.  

1. Locate your Kernel class in app/App/Console/Kernel.php and add the following two lines to your module commands array  
```php
\SlimSkeleton\Auth\Console\Commands\ConsoleAuthCommand::class,
\SlimSkeleton\Auth\Console\Commands\ConsoleDatabaseCommand::class,
```
2. Your class should now match the code below
```php
<?php

namespace App\Console;

use SlimSkeleton\Console\KernelInterface;

class Kernel implements KernelInterface
{
    protected $moduleCommands = [
        \SlimSkeleton\Auth\Console\Commands\ConsoleAuthCommand::class,
        \SlimSkeleton\Auth\Console\Commands\ConsoleDatabaseCommand::class,
    ];

    protected $defaultCommands = [
        \SlimSkeleton\Console\Commands\Generator\ConsoleGeneratorCommand::class,
        \SlimSkeleton\Console\Commands\Generator\ControllerGeneratorCommand::class,
    ];

    public function getCommands(): array
    {
        return array_merge($this->defaultCommands, $this->moduleCommands);
    }
}
```