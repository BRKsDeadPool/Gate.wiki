#### Now we can use the permissions we created on the app routes

To do that we just have to use the gate middlewares.

on routes.php or api.php

```php
Route::group(['prefix'=>'post'], function () {
    Route::post('create', [
        'uses' => 'SomeController@someMethod',
        'middleware' => 'can:create-posts',
    ]);
    Route::put('edit/{post}', [
        'uses' => 'SomeController@someMethod',
        'middleware' => 'can:edit-posts',
    ]);
    Route::get('publish/{post}', [
        'uses' => 'SomeController@someMethod',
        'middleware' => 'can:publish-posts',
    ]);
    Route::delete('delete/{post}', [
        'uses' => 'SomeController@someMethod',
        'middleware' => 'can:delete-posts',
    ]);
});
```

Now only the logged users with permissions can perform the above actions! This is a good start for you with this package, i will let the rest with you.

Now visit the [Api Docs](https://brksdeadpool.github.io/GateManager/)