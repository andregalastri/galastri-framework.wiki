Any URL set in the `\app\config\url-tags.php` file.

which each key is a tag and its value a URL, internal or external. It works as a alias name, that is replaced by any redirection function in the framework.

The URL Tag configuration is an associative array that needs to be set as follows:
- **Key**: A tag name that identifies the URL.
- **Value**: An URL, internal or external that will be used when the tag name is used.

*Example of **url-tags.php**:*
```php
[
    'contact' => '/business/contact',    // internal URL.
    'userProfile' => '/user/%s/profile', // internal URL with printf flags.
    'google' => 'https://google.com',    // external URL.
];
```