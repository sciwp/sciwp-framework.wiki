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
$wormvc->routeManager()->route('delete', '/blog/{permalink|[a-z]{20}}', 'Wormvc\App\Controller\Blog@delete');
```

### Route expression

When creating a route using the route method of the route manager, you must specify the matching route using the seconds parameter. You can specify static routes like the next one, which is supposed to provide the same result when accessing the the URL:

```
$wormvc->routeManager()->route('get', '/a-simple-route', 'Wormvc\App\Controller\Simple@show');
```
You can also specify dynamic parameter between braces
