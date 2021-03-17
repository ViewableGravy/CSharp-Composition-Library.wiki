# Overview
  The component factory is a fundamental concept of this library and is used to create components for an entity. While the developer must decide whether to create a single factory or multiple for specific areas of the program, the primary design is to create one factory that is passed to every new entity that is created. The methods for creating components are the public methods for the entity and the logic for controlling the factory and creating components is abstracted so the program itself should never have to manually interact with the factory other than constructing it and passing it to entities.

# Constructor
## ComponentFactory(params Assembly[] assemblies)
### Overview
  Takes the assemblies that contain the components you have created and wish to use, it will include all the components that do not include the [exclude] tag and are inheriting from either IComponent or Component

### Parameters
  * **assemblies:** A reference to the assembly/ies with your components

### Example
```cs
  var componentFactory = new ComponentFactory(Assembly.GetExecutingAssembly());
  Entity waterCup = new WaterCup(componentFactory);
```

## ComponentFactory(params Type[] iComponents)
### Overview
  Takes a list of component types and adds them to the list of create-able components. Note: Ignores the [Exclude] Attribute by design

### Parameters
  * **iComponents:** A list of components that you wish to be createable

### Example
```cs
  var componentFactory = new componentFactory(new List<Type> 
  {
      typeof(WaterBucket),
      typeof(LavaBucket),
      typeof(EmptyBucket)
  });

  Entity bucket = new Entity(componentFactory);
  bucket.AddComponent<EmptyBucket>();
```