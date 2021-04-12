Route parameter that sets methods to be executed based on the request method, like POST, PUT, GET, etc.

*Needs to be a **`array`** or **`false`**.*

The array needs to be set as follows:
- **Key**: Request method, like GET, POST, PUT, DELETE, and others.
- **Value**: The method that will be called in the route controller. It is required that the name of the method here is preceed by @, for better readability.
  
*Example:*
```php
'requestMethod' => [
    'POST' => '@myPostMethod',
    'PUT' => '@myPutMethod',
],