The [[Model]] class allow you to map database table to an object entity.

### Create model
---

```php
class User extends Model {
  // Define the target database table and primary key,
  // 'id' is the default.
  const _PRIMARY_KEY_ = "users.id"

  public $id,
         $email,
         $name;
}
```

### Retrieve all records
---

```php
$users = User::all();
```

The `all` method accept pagination arguments

```php
// Return page 2 with limit 20
$users = User::all(2, 20);
```

### Perform where clause
---
The `where` method specifies the WHERE fragment of a SQL query.

```php
// Return all users with gmail's email
$users = User::where("email LIKE '%@gmail.com'");
```

### Create new record
---

```php
User::create([
  "name"  => "Mario",
  "email" => "mario.rossi@gmail.com"
]);
```