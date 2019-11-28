To use Pug as a template engine in Symfony 4 or 5, you need to follow those steps:

## config/services.yaml

Add the templating.engine.pug service:
```yml
services:
    templating.engine.pug:
        public: true
        autowire: false
        class: Pug\PugSymfonyEngine
        arguments:
            - '@kernel'
```

## config/packages/framework.yaml

Add pug in the engines setting:
```yml
framework:
    templating:
        engines: ['pug', 'twig', 'php']
```

## config/bundles.php

In order to use pug cli commands, you will also need to add `Pug\PugSymfonyBundle\PugSymfonyBundle`
to your **config/bundles.php**.

```php
<?php

return [
    Pug\PugSymfonyBundle\PugSymfonyBundle::class => ['all' => true],
    // ... other bundles
```