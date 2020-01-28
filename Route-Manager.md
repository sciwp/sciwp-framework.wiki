With Sciwp you can define routes in the same way you would define them with any other framework. The routes usually match a file, a function or a class or controller method, which is in charge of parsing the incoming data and provide a response.

Routes can can answer to one or many REST methods. You can create an API with different endpoints or just return a standard HTTP response using a standard response or an asynchronous one.

## Defining Routes

To create a new route you need to use the route manager, which is also called router. Here is an example of how to create a route using the route method, which will create a new route and register it into the **route manager**:

```
use Wormvc\Wormvc\Manager\RouteManager;

$routeManager = RouteManager::instance();
$routeManager->route('get', '/blog/{permalink|[a-z]{20}}', 'Wormvc\App\Controller\Blog@view');
```
You can create a new route using the **route** method of the **Template Manager**. The first parameter is the request method, the second parameter is the route and the third parameter is the action to execute, which can be a method, a function or a file.

There ware more ways of creating routes. You can create a new instance of the **Route** class and then register it into the **Route Manager**:

```
use Wormvc\Wormvc\Manager\RouteManager;
use Wormvc\Wormvc\Route;

$new_route = new Route('get', '/blog/{permalink|[a-z]{20}}', 'Wormvc\App\Controller\Blog@view');

$routeManager = RouteManager::instance();
$routeManager->registerRoute($new_route);
```

### Request methods

When creating a route, the first parameter indicates the request method, which can be **get**, **post**, **put**, **patch** or **delete**. You can also specify an **array of request methods** so the endpoint answers to more than one methods, or use **any** for the endpoint to answer all request methods.

For example, if you want to specify a delete method which will be in charge of deleting posts, the route might be the next one:

```
$routeManager->route('delete', '/blog/{permalink|[a-z]{20}}', 'Wormvc\App\Controller\Blog@delete');
```

### Route expression

When creating a route using the route method of the route manager, you must specify the matching route using the second parameter. You can specify static routes like the next one, which is supposed to provide the same result when accessing the the URL:

```
$routeManager->route('get', '/a-simple-route', 'Wormvc\App\Controller\Simple@show');
```
In the previous example, the route will answer to the get request _/a-simple-route_.

You can also specify dynamic parameter or variable between braces. 
```
$routeManager->route('get', '/cars/{model}', 'Wormvc\App\Controller\Cars@view');
```

To give an example, the previous example will answer to the get request _/cars/seat_, _/cars/ford_ and _/cars/any-model_.

To make a parameter optional, just append a question mark after it:

```
$routeManager->route('get', '/cars/{model?}', 'Wormvc\App\Controller\Cars@view');
```
Now the route will answer to the requests _/cars_ and _/cars/any-car_.

It's also possible to set some conditions for the specified parameters in the route definitions using a regular expression. For example, you might want to limit the format of the model name to the letters which go from a to z and also limit the model length to 10 characters. To do so, you would write the regular expression after the variable name, separated with a vertical bar:

```
$routeManager->route('get', '/cars/{model|[a-z]{10}', 'Wormvc\App\Controller\Cars@view');
```

Another way to define parameter requirements is to use a where clause after the route definition, so the previous example is equivalent to this one:
```
$routeManager->route('get', '/cars/{make}', 'Wormvc\App\Controller\Cars@view')->where('make', '[a-z]{10}');
```

You also specify additional where clauses:

```
$routeManager->route('get', '/cars/{make}/{model}', 'Wormvc\App\Controller\Cars@view')->where('make', '[a-z]{10}')->where('model', '[a-z0-9]{10}');
```

### Actions

The action is the third parameter you need to define a route, and is the function or method which will be executed. You can specify a function, a method or a file:

If you want the route to use a function, you can add in in this way:
```
$routeManager->route('get', '/cars/{make}/{model}', function($make, $model) {
  echo('Make: ' . $make . ' | Model: ' . $model);
});
```
The parameters of the function are optional, as you will also be able to get the parameters from the request.

You can also specify a method of a class formatted as _class@method_. You can use the request object to get the parameters or specify them in the definition of the class method.

```
$routeManager->route('get', '/cars/{make}/{model}', 'App\Controller\Car@showCar');
```

In the previous example, a a new instance of the class Car will be created when a user access the matching route, and the showCar method will be called. An new instance of the specified class will always be created unless the singleton pattern or the included Singleton trait is used. If you call a static method using the _class@method_ action format, a the new instance will also be created.

If you just want to execute a static method of a class without creating a new instance, you can define the action using the _class::method_ format. Here is an example:

```
$routeManager->route('get', '/cars/{make}/{model}', 'App\Controller\Car@showCarStaticMethod');
```

Please note that the actions defined with the _class::method_ actions just work when referencing a static method.

it's also possible to use use a file as an action. When a user access the matching route, the the specified file will be include. You must specify the full path of the file. Here is an example:

```
$routeManager->route('get', '/cars/{make}/{model}', $plugin->getDir().'/app/files/actionFile.php');
```

And this has covered all aspects related to the Route Manager.
