The [[File]] module expose utilities for working with virtual filesystems.

### Mounting Virtual Filesystems
---

You can register a Virtual Filesystem (VFS) handler via the `mount` method.

```php
File::mount($alias, $driver, $options = null)
```

The simplest VFS is `memory`, a non-persistent temporary filesystem.

```php
// Mount memory VFS to 'mem' handle
File::mount('mem','memory');
```

If a VFS needs some options for setup you can pass them via a dictionary.

For example, the `native` VFS, who maps an OS Filesystem path to an handle, needs the base path to be used as its root.

```php
// Mount temp directory to 'tmp' handle
File::mount('tmp','native', [
    'root' => sys_get_temp_dir(),
]);

// Mount ./app/uploads directory to 'uploads' handle
File::mount('uploads','native', [
    'root' => __DIR__.'/app/uploads',
]);
```
