Wormvc allows to create models, link them to database tables and execute queries directly from the models in the same way you would do it with any other PHP framework. The idea behind the Wormvc core Model class is to provide a zero configuration abstraction, so the model just works by setting the database table matching the model.

## How to create models with Wormvc

To create a model you just need to extend the class **YourPlugin\Wormvc\Model**. The attributes of the class will be stored in the $attributes array, which will be mapped with the table attributes. You don't need to define the attributes in the class definition, as it's only rquired when you want to assign a default value for some attributes. Here is an example of how to create a model:
```
namespace MyPlugin\App\Models;
use MyPlugin\Wormvc\Model;

class Orc extends Model;
{
  protected $attributes = [
    'faction' => 'horde',
  ];
}
```
And the model is created. You don't need to configure anything else if you don't want to. The class Orc will be matched with a table which name is the **plural** of **Orc**, in lowercase. The **wordpress table prefix** will also be added by default, so, for this model to work, the database table should be named **wp_orcs** if the prefix of the tables is the default one.

Let's create a instance of the Orc class and assing values to some attributes:

```
use \MyPlugin\App\Models\Orc;

$orc = new Orc([
  'name' => 'Thrall',
  'job' => "warchief'
]);
```
As you can see, When creating a new instance, the attributes are sent with an array. You can also create instance using the create method:

```
$orc = Orc::create([
  'name' => 'Thrall',
  'job' => "warchief'
]);
```
## How to add or get attributes

In Wormvc the attributes of the models are stored in the **$attributes** array, but you can set or get the attributes just like a standard attribute of any other PHP class, as Wormvc hooks into the **__get** and **__set** magic methods:

```
// Set an attribute
$orc->faction = 'alliance';

// This will print _alliance_
echo($orc->faction);
```
## How to save a model instance

The attributes represent the data which is usually mapped to a database, which is the WordPress database by default. To save or store an instance into the database you just to use the **save** method:
 
```
$orc->save();
```
When a model is saved, the id of the object will be added to the model as an attribute.

## How to update a model instance

If you update some attributes and then want to update the model into the database, just use the save method again.
```
$orc->faction = 'neutral';
$orc->save();
```

## How to delete a model instance

If you update some attributes and then want to update the model into the database, just use the save method again.
```
$orc->faction = 'neutral';
$orc->save();
```
