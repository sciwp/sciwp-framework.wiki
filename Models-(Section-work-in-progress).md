Wormvc allows to create models, link them to database tables and execute queries directly from the models in the same way you would do it with any other PHP framework.

## How to create models with Wormvc

To create a model you just need to extend the class **YourPlugin\Wormvc\Model**. The idea behind the Wormvc Model class is to provide a zero configuration abstraction, so the model just works by setting the database table matching the model. No getter or setter method are required for the model properties. Of course you will also be able to configure all fields manually.



