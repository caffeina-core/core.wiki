<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [### Retrieve a value](####-retrieve-a-value)
  - [Retrieve a value](#retrieve-a-value)
- [### Setting a value](####-setting-a-value)
  - [Setting a value](#setting-a-value)
- [### Delete a cached key](####-delete-a-cached-key)
  - [Delete a cached key](#delete-a-cached-key)
  - [Flush all cached keys](#flush-all-cached-keys)
- [### Flush all cached keys](####-flush-all-cached-keys)
  - [Check if a key is cached](#check-if-a-key-is-cached)
- [### Check if a key is cached](####-check-if-a-key-is-cached)
  - [Increment/Decrement a value](#incrementdecrement-a-value)
- [### Increment/Decrement a value](####-incrementdecrement-a-value)
  - [Changing caching strategy/driver](#changing-caching-strategydriver)
- [### Changing caching strategy/driver](####-changing-caching-strategydriver)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

The Cache module allow you to handle an object persistence between requests and store heavy-computing persistent data.


### Retrieve a value
---

The simplest way to retrieve a value from cache is via the `get` method.

```php
$shares = Cache::get('shares');
```

You can optionally pass a default value and an expire time. The dafault value can be either a mixed or a callable. If you pass the latter it will invoked and the returned value will be used as the default value.

```php
$help = Cache::get('help',true);

$shares = Cache::get('shares',function(){
   return calc_user_shares();
});
```

**Important**: When the default value is used (from a cache miss), the cache value will be setted.

```php
$value_generator = function(){
	return time();
};

echo Cache::get('memento',$value_generator); // (Cache MISS) returned : 1389122001 ($value_generator called)
echo Cache::get('memento',$value_generator); // (Cache HIT) returned : 1389122001
echo Cache::get('memento',$value_generator); // (Cache HIT) returned : 1389122001

```

### Setting a value
---

You can set a value for a key with the `set` method.

```php
Cache::set('friend_or_foe','friend');
```

You can pass an optional `expiration` parameter in seconds.

```php
Cache::set('friend_or_foe','friend',15); // Expire in 15 sec

echo Cache::get('friend_or_foe'); // friend
sleep(20);
echo Cache::get('friend_or_foe'); // (no value)

```

### Delete a cached key
---

You can delete a cached key with the `delete` method.

```php
Cache::delete('friend_or_foe');
```

### Flush all cached keys
---

You can delete all cached keys with the `flush` method.

```php
Cache::flush();
```

### Check if a key is cached
---

You can delete a cached key with the `exists` method.

```php
if ( Cache::exists('user_info') ) { ... }
```

### Increment/Decrement a value
---

You can increment/decrement a cached key value with the `inc` and `dec` methods.

**Example**

```php
Event::on('user.login',function(){
	Cache::inc('user.logged');
});

Event::on('user.logout',function(){
	Cache::dec('user.logged');
});

```

Default inc/dec value is 1, you can however change it by passing the increment/decrement value as the second parameter of the inc/dec methods.

```php
Event::on('boss.killed',function(){
	Cache::inc('user.score',1000);
});
```

### Changing caching strategy/driver
---

You can choose the Cache driver via the `using` method. The optional second parameter is dictionary of init paramenters to pass to the selected driver.

The default driver is **Memory**, a request-only persistent storage.

**Example**

```php
// Use File-based caching
Cache::using('File',[
	'cache_dir' => __DIR__ . '/cache'
]);
```
