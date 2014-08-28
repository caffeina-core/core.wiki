The [[File]] module expose utilities for working with files.


### Read content
---

```php
$content = File::read('./myfile.txt');
```

### Write content
---

```php
File::write('./export.txt',$output);
```

### Append content
---

```php
File::append('./test.log',"An entry.");
```

### Search files
---

```php
$recursive = true;
foreach ( File::search(__DIR__,'*.jpg',$recursive) as $path ) {
  echo $path, "\n";
}
```

```
/usr/local/test/1.jpg
/usr/local/test/imgs/1.jpg
/usr/local/test/imgs/2.jpg
/usr/local/test/imgs/other/1.jpg
/usr/local/test/imgs/other/2.jpg
/usr/local/test/imgs/other/3.jpg
```
