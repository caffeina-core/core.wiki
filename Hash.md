The [[Hash]] module allow you to make hashes of variables.

### Create an hash from a value
---

```php
$data = [1,2,3];
$hash = Hash::make($data);
echo $hash;
```
```
262bbc0aa0dc62a93e350f1f7df792b9
```

### Verify if an hash matches a value
---

```php
var_dump(
  Hash::verify([1,2,3],'262bbc0aa0dc62a93e350f1f7df792b9'),
  Hash::verify([1,2,3,4],'262bbc0aa0dc62a93e350f1f7df792b9')
);
```
```
bool(true)
bool(false)
```