
Add service provider to configuration in Laravel to be able to run the commands.


```php
Ksoft\Klaravel\ServiceProvider::class,
```

#### for Lumen

Enable facades, eloquent, configuration handler and service provider.

```php
$app->withFacades();
$app->withEloquent();

$app->configure('ksoft');
...
/*
|--------------------------------------------------------------------------
| Register Service Providers
|--------------------------------------------------------------------------
 */
...
$app->register(Ksoft\Klaravel\ServiceProvider::class);
...


```