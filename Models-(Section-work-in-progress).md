Wormvc allows to create models, link them to database tables and execute queries directly from the models in the same way you would do it with any other PHP framework. The idea behind the Wormvc core Model class is to provide a zero configuration abstraction, so the model just works by setting the database table matching the model.

## Defining Models

To create a model you just need to extend the class **YourPlugin\Wormvc\Model**. Here is an example of how to create a model:

```
namespace MyPlugin\App\Models;
use MyPlugin\Wormvc\Model;

class Orc extends Model;
{
}
```
And the model is created. You don't need to configure anything else if you don't want to.

### Instantiation

You can create a new instance of a model like with any other PHP class:

```
use \MyPlugin\App\Models\Orc;

$orc = new Orc([
  'name' => 'Thrall',
  'job' => "warchief'
]);
```

As you can see, When creating a new instance, the attributes are sent along with an array. You can also create it by using the create static method:

```
use \MyPlugin\App\Models\Orc;

$orc = Orc::create([
  'name' => 'Thrall',
  'job' => "warchief'
]);
```
## Model attributes

In Wormvc the attributes of the models are stored in the **$attributes**. The attributeswill be mapped with the model database table. You can set or get the attributes just like a standard attribute of any other PHP class, as Wormvc hooks into the **__get** and **__set** magic methods:

```
// Set an attribute
$orc->faction = 'alliance';

// This will print _alliance_
echo($orc->faction);
```
You don't need to define the attributes in the class definition, as they will be mapped automatically based on its name with the database fields. However, you can use the $attributes array to set default values to the model attributes:

### Default attributes

Let's create a instance of the Orc class and assing default values to some attributes:

```
namespace MyPlugin\App\Models;
use MyPlugin\Wormvc\Model;

class Orc extends Model;
{
  protected $attributes = [
    'faction' => 'horde'
  ];
}
```
## Model Conventions

The previous example was simple, but there are some consideration and conventions you need to know.

### Table Names

The class Orc we previously created will be matched with a table which name is the **plural** of **Orc**, in lowercase. The **wordpress table prefix** will also be added by default, so, for this model to work, the database table should be named **wp_orcs** if the prefix of the tables is the default one.

You can customize moth the table name and the database prefix using the **TABLE_NAME** and the **TABLE_PREFIX** constansts. You can write any name for the name of the table and enable or disache the TABLE_PREFIX setting it to _true_ or to `false`.

```
namespace MyPlugin\App\Models;
use MyPlugin\Wormvc\Model;

class Orcs extends Model;
{
  // The table name
  const TABLE_NAME = 'orcs_table';

  // Enable or disable the table prefix
  const TABLE_PREFIX = false;
}
```
In this example we are Assigning the table `orcs_table` to the **Orc** model and disabling the table prefix so it's not prended to the table name. The prefix is enabled by default.

### Primary key

Wormvc assumes that each table has a primary key column named `id`. You can define another colum for the primary key by using the **PRIMARY_KEY** constant in the model definition:

```
namespace MyPlugin\App\Models;
use MyPlugin\Wormvc\Model;

class Orc extends Model;
{
  // Primary key column name
  const PRIMARY_KEY= 'orcId';
}
```
In this examble we assign the column orcId as the primary key column for the model.

### Auto increment

By default, a new field with an auto incremente value is expected for the primary key by default. However, this can be disabled by setting the value off the **AUTO_INCREMENT** constant to false. Here is an example:

```
namespace MyPlugin\App\Models;
use MyPlugin\Wormvc\Model;

class Orc extends Model;
{
  // Disable auto increment
  const AUTO_INCREMENT= false;
}
```
When disabling the auto increment option, you should also set a value for the primary key of each model instance, as it will not be generated automatically by the database. If the primary key value is not set and the model is saved, a unique id will be generated, although it will not have a relation with the primary key value of the previous element wich was saved.

## Save, Update and Delete operations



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
