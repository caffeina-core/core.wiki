<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [### Bind to database](####-bind-to-database)
  - [Bind to database](#bind-to-database)
- [### Execute a SQL statement](####-execute-a-sql-statement)
  - [Execute a SQL statement](#execute-a-sql-statement)
- [### Retrieve a single value](####-retrieve-a-single-value)
  - [Retrieve a single value](#retrieve-a-single-value)
  - [Retrieve rows](#retrieve-rows)
- [### Retrieve rows](####-retrieve-rows)
  - [Retrieve all results](#retrieve-all-results)
- [### Retrieve all results](####-retrieve-all-results)
  - [Insert a new row](#insert-a-new-row)
- [### Insert a new row](####-insert-a-new-row)
  - [Update a single row](#update-a-single-row)
- [### Update a single row](####-update-a-single-row)
  - [Delete a single row](#delete-a-single-row)
- [### Delete a single row](####-delete-a-single-row)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

The SQL module expose a shorthand for common database methods extending the PDO layer.

### Bind to database
---

You can bind the SQL module to a database with a DSN (Data Source Name) string via the `connect` method.
Connection is lazy-loaded at the first database access.

```php
SQL::connect('mysql:host=localhost;dbname=test','root','password');
```

### Execute a SQL statement
---

You can execute a SQL statement with the `exec` method. The query will be prepared and you can pass optional binding parameters as last function argument.

```php
SQL::exec('TRUNCATE TABLE `users`');

SQL::exec('DELETE FROM `users` WHERE `age` < 16');
```

### Retrieve a single value
---

The `value` method executes the query, with the optional parameters and returns the first column of the first row of the results.

```php
$total_users = SQL::value('SELECT COUNT(1) FROM `users`');

$user_is_registered = !!SQL::value('SELECT 1 FROM `users` WHERE username = :usr_name',[
  'usr_name' => $username
]);
```


### Retrieve rows
---

The `each` method executes the query, with the optional parameters and runs the passed callback with the current row object for every row of the results.

```php
SQL::each('SELECT * FROM `users`',function($user){
  echo '<li><a href="mailto:', $user->email ,'">', $user->name ,'</a></li>';
});
```

### Retrieve all results
---

The `all` method is used to retrieve all results in a single call.

```php
echo json_encode( SQL::all('SELECT `name` , `email` FROM `users`') );
```


### Insert a new row
---

The `insert` method is used to insert into a defined table a new row, passed as an associative array.

```php
$inserted_item_id = SQL::insert('users',[
  'name'     => 'Stannis Baratheon',
  'password' => 'im_the_one_true_king',
]);
```

### Update a single row
---

The `update` method is used to change a single row data, passed as an associative array.

```php
SQL::update('users',[
  'id'       => 321,
  'name'     => 'King Stannis Baratheon',
]);
```

You can also override the name of the primary key column as the third function parameter, default is `id`

```php
SQL::update('users',[
  'email'    => 'stannis@baratheon.com',
  'name'     => 'King Stannis Baratheon',
],'email');
```

### Delete a single row
---

The `update` method is used to change a single row data, passed as an associative array.

```php
SQL::update('users',[
  'id'       => 321,
  'name'     => 'King Stannis Baratheon',
]);
```

