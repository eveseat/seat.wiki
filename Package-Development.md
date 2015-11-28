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

## package structure
From here you pretty much free to do what you want. How you structure the package will obviously depend on what exactly your package provides. In principle, I prefer to follow the same package structure as Laravel does for web / console features. Since we are going to be providing web features with the API, we will quickly create a few folders in preparation for this. I know beforehand that we are going to need a model to store API tokens; middleware to authenticate API requests; routes and controllers for the actual api logic (preferably making use of the *eveapi/services* repository classes for data access) as well as a few web views for administrators to generate API tokens for applications. With that in mind, the initial structure looks as follows:

```
├── composer.json
└── src
    ├── ApiServiceProvider.php
    ├── Config
    ├── Http
    │   ├── Controllers
    │   └── Middleware
    ├── Models
    ├── database
    │   └── migrations
    └── resources
        └── views
```

This will obviously change as we progress making the package.

## routes and controllers
To start testing the API, we need to add a route and controller to process some requests and responses. My routes.php will have a global `Route::group()` to encapsulate the routes in the **Seat\Api** namespace as well as prefix them with `api/`.

```php
// File: routes.php
Route::group([
    'namespace' => 'Seat\Api\Http\Controllers',
    'prefix' => 'api'
], function () {

    // Logic here
});
```

Next, I add some logic with a route to `/`, update the base frameworks `composer.json` to autoload the **Seat\Api** namespace from the directory where my package lives, run `composer dump-autoload` and add the service provider to the *eveseat/seat* repositories `app.php` providers array. Lastly, I add a method to the service provider to load the routes and call it form the `boot()` method in the generated stub.

```php
/**
* Include the routes
*/
public function add_routes()
{

    if (!$this->app->routesAreCached()) {
        include __DIR__ . '/Http/routes.php';
    }
}
```
As a final test, I check that my route is accessible from a booted SeAT app. :)

## middleware
To auth our API requests, we are going to go with token based authentication for now. We want users to present us with a `X-Token` header (from a valid allowed src IP address) before they may proceed with their request. To do this, we will filter requests using middleware. Thankfully, again, Laravel comes with a command to stub us some empty middleware. Run `php artisan make:middleware ApiToken` and copy it to your projects `Middleware` folder. Next we should register the middleware in our service provider. I do this by adding a method and calling it in `boot()`.

```php
/**
 * Include the middleware needed
 *
 * @param $router
 */
public function add_middleware($router)
{

    // Authenticate checks that the token is valid
    // from an allowed IP address
    $router->middleware('api.auth', ApiToken::class);

}
```