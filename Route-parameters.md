These are parameters that are passed through the nodes as the routing is resolving. For example: 
```php
return [
    '/' => [
        'projectTitle' => 'My Project',
        '@main' => [],

        '/page1' => [
            '@main' => [],
        ],

        '/page2' => [
            'projectTitle' => 'Other project',
            '@main' => [],
        ],
    ],
];
```
In the example above, the route paramater `projectTitle` is set in the index node `/`. When this parameter is accessed in the `main()` method of the `Index` class, the value will be *My Project*.

Now, if the request URL is */page1*, the method `main()` called will be of the `Page1` class. As the `projectTitle` is a route parameter, if it is accessed in this class's method, the value still will be *My Project*. This happens because the route parameter remains the same through the route, unless it is changed by another parent node.

As you can see, if the request URL is */page2*, the method `main()` called will be of the `Page2` class. The `projectTitle` parameter here was changed, because the the parent node sets a new value to it. So, if it is accessed in this class's method, the value will be *Other Project* instead of *My Project*.

Route parameters are:
- `offline` : `bool`
- `projectTitle` : `null|string`
- `pageTitle` : `null|string`
- `authTag` : `null|string`
- `authFailRedirect` : `null|string`
- `forceRedirect` : `null|string`
- `namespace` : `null|string`
- `notFoundRedirect` : `null|string`
- `output` : `string`
- `browserCache` : `null|int`
- `viewTemplateFile` : `null|string`
- `viewBaseFolder` : `null|string`
- `defaultmessage` : `array`
