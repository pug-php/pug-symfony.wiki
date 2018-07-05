To use Pug as a template engine in Symfony 4, you need to follow those steps:

## app/config/config.yml

Add the templating.engine.pug service and pug in the engines setting:
```yml
services:
    templating.engine.pug:
        class: Pug\PugSymfonyEngine
        arguments: ["@kernel"]

framework:
    templating:
        engines: ['pug', 'twig', 'php']
```

## app/AppKenel.php

In order to use pug cli commands, you will also need to add `Pug\PugSymfonyBundle\PugSymfonyBundle`
to your **app/AppKenel.php**.

```php
    new Symfony\Bundle\FrameworkBundle\FrameworkBundle(),
    new Pug\PugSymfonyBundle\PugSymfonyBundle(),
    // ... other bundles
```