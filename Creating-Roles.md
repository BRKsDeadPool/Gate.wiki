#### Now, let's create the roles.


Let's create the roles manually using Laravel's Tinker, but you can use any logic, maybe a Route or an artisan command.


The method for this:

```php
Route::create('someName','someDescription');
```
Type on the console
```php
php artisan tinker
Role::create('admin','The boss');
Role::create('editor','The manager');
Role::create('writer','The employer');
```

Done! That is it! Simple, isn't ?

Now we need to assign this roles to some user, otherwise it would be useless to create roles '-' 

To do that we just need to type on the tinker console:

```php
use App\User;

User::find(someId)->assignRole('admin');
User::find(someId)->assignRole('editor');
User::find(someId)->assignRole('writer');
```

Now these users has a role on the app, a user can have as many roles as you wish to. And a role can belong to as many users as you need.

But we actualy don't give any permissions to these users, right ? let's do this on the next part of the tutorial.