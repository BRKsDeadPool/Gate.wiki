So let's install the package.

On the package **root** type on the console
```
composer require brksdeadpool/gate-manager
```

Inside **config/app.php** add the following:

```php
BRKsDeadPool\Gate\GateServiceProvider::class,
```

Add the Facade Alias

```php
'Role' => BRKsDeadPool\Gate\Facades\RoleManager::class,
'Permission' => BRKsDeadPool\Gate\Facades\PermissionManager::class,
```

Type on the console
```
php artisan vendor:publish
php artisan migrate
```

You are done, on the next part of the episode i will demonstrate how to create roles for our blog app.