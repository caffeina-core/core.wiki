The [[Messages]] module allow you pass messages between requests.

Getting a message (or all) delete them from session.

### Get all messages
---

Get (and remove from stash) all the messages.

```php
$all_messages = Messages::all();

print_r(Messages::all());
```

```
false
```

### Get a single message
---

Get (and remove from stash) a single message.

```php
echo Messages::get('error');
```

### Set a message
---

```php
Messages::set('error',"There wan an error!");
```

