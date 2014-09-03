The [[Email]] modules will allow you to send email messages via various services providers.


### Choosing the email service
---

You can choose the Email service via the `using` method. The optional second parameter is dictionary of init paramenters to pass to the selected driver.

The default driver is **Native**, the a service that uses the PHP `mail` function.

```php
Email::using('native');
```

Init a service with parameters :

```php
Email::using('SMTP',[
  'host' => 'smtp.starkindustries.com',
  'port' => 25,
  'username' => 'tony',
  'password' => 'pepperpotts',
]);
```