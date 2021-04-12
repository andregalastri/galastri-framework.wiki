This is the controller created by the user, that will be call based on the route configuration.

The route controller is a class that refers to the parent node, by default. The child nodes of the parent node will work as methods inside this class and they are called route methods. The route controller needs to inherit the core controller.

Other methods can be created inside the route controller, for a clean code, but the only that will be called in the route will be the route method.

There is also special methods `__doBefore()`, `__doAfter()` and the *request methods*.