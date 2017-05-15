#### Now that we have some roles, lets give them some permissions!

To do that you just need to create a Permission and assign it to the role

The method to create a Permission and assign it:
```php
Permission::create('someName','someDescription'); // Create the Permission

Role::givePermission('someRoleName','somePermissionName'); // Assign it to the role
```

So, in order to continue the tutorial i will create the permissions and assign it to the roles:

On the tinker console type
```php
Permission::create('create-posts','Can create posts');  // Create posts permission.
Permission::create('edit-posts','Can edit posts');  // Edit posts permission.
Permission::create('publish-posts','Can publish posts'); // Publish posts permission.
Permission::create('delete-posts','Can delete posts'); // Delete posts permission.

Role::givePermission('admin','create-posts'); // Give Create posts permission.
Role::givePermission('admin','edit-posts'); // Give Edit posts permission.
Role::givePermission('admin','publish-posts'); // Give Publish posts permission.
Role::givePermission('admin','delete-posts'); // Give Delete posts permission.

Role::givePermission('editor','edit-posts'); // Give Edit posts permission.
Role::givePermission('editor','publish-posts'); // Give Publish posts permission.

Role::givePermission('writer','create-posts'); // Give Create posts permission.
```

Done! The users now have permissions to create, edit, publish or delete posts.

Now we can use these permissions on the app routes, i will show you how.
