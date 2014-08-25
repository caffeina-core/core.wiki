<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [### Appending data to the response](####-appending-data-to-the-response)
  - [Appending data to the response](#appending-data-to-the-response)
- [### Changing the content type](####-changing-the-content-type)
  - [Changing the content type](#changing-the-content-type)
- [### Adding an header to the response](####-adding-an-header-to-the-response)
  - [Adding an header to the response](#adding-an-header-to-the-response)
  - [Get all defined headers](#get-all-defined-headers)
- [### Get all defined headers](####-get-all-defined-headers)
  - [Get response body](#get-response-body)
- [### Get response body](####-get-response-body)
  - [Set the entire response body](#set-the-entire-response-body)
- [### Set the entire response body](####-set-the-entire-response-body)
  - [Set the HTTP response status](#set-the-http-response-status)
- [### Set the HTTP response status](####-set-the-http-response-status)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

The Response module wrap and handles the payload sended to the request agent.

### Appending data to the response
---

Append a string to the response buffer via the `add` method.

```php
Response::add('Hello world!');
```

### Changing the content type
---

The `type` method accepts a MIME type string (or a `Response::TYPE_*` constant) for the body content type.

```php
Response::send();
```


### Adding an header to the response
---

The `header($name, $value)` method set an header for being sended to the request agent.

```php
Response::header('Authorization','Bearer mF_9.B5f-4.1JqM');
```

```
Authorization: Bearer mF_9.B5f-4.1JqM
```

### Get all defined headers
---

```php
$response_headers = Response::headers();
```

### Get response body
---

```php
$response_body = Response::body();
```

### Set the entire response body
---

You can set the entire response body by passing a parameter to the `body` method.

```php
Response::body($new_body);
```

### Set the HTTP response status
---

You can set the HTTP response status with the `status` method.

```php
Response::status(401);
```

The `error($code, $message='')` method is used to pass errors. 

> This method triggers the `core.response.error` event.

```php
Response::error(401, "User not authorized");
```