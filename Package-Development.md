![SeAT](http://i.imgur.com/aPPOxSK.png)
## introduction
So, you want to write a SeAT package? Hopefully this guide helps you along the way!  
This guide was written while writing the API package for SeAT [here](https://github.com/eveseat/api). I figured it would be best to try and capture the process as I am going through it to help in case I miss any important details.

## background notes
I think its important to keep in mind a few things about how SeAT is put together. The most important being a brief description of what each core package offers, and how you can integrate with them. For a breakdown on what the core package provide, please refer the to breakdown [here](Core-Package-Breakdown).

## getting started
The very first thing to do is prepare the empty git repository on say Github, as well as the composer package itself. Clone a clean repo, and run `composer init`, answering any questions. Once that is done, edit the resultant `composer.json` and prepare the `autoload` block. SeAT core follows the [PSR-4](http://www.php-fig.org/psr/psr-4/) autoloading standard. I will suggest you do the same. For some more detailed composer info, refer to the docs [here](https://getcomposer.org/doc/01-basic-usage.md). For the API package, I am going to autoload **Seat\Api** from the `src` directory using PSR-4.

## service provider
As mentioned in the package breakdowns [here](Core-Package-Breakdown), the *eveseat/seat* repository bootstraps the packages via service providers. This is actually a Laravel convention that SeAT just follows. To get our package ready, we need to create a service provider. Thankfully there is a command to stub a new one for us. For the API package, I just ran `php artisan make:provider ApiServiceProvider` and copied the resultant file from `app/Providers` to my packages `src/` directory. Our packages file structure now looks as follows:

```text
├── composer.json
└── src
    └── ApiServiceProvider.php
```

