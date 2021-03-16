# Overview:

The Entity class is one of the main concepts within this library and allows for the usage of your implementing components within an object.

Custom "Entities" within the application should extend this class if they wish to utilise a Composition programming paradigm and properly utilise custom components implementing the IComponent interface or extending the abstract class: Component

The Instantiated Entity Object is able to add, retrieve, query and remove Components along with several other features as the software requires, allowing for freedom to modify and interact with objects dynamically during runtime in order to fit the needs of the application better. 

The Entity class contains 6 public methods and 1 constructor that can be used to interact with the entities components

# Constructor
## Entity(ComponentFactory _componentFactory)
  The Entity takes a reference to the [ComponentFactory] that allows for the creation of your custom components. This ComponentFactory is passed into the constructor as a reference. Often there is one component factory for the solution, in this case it may make sense to pass in the reference from the constructor of the extending class but if there are multiple factories then it would make sense to pass it in from elsewhere in the code

# Methods
## AddComponent\<T\>(params object[] parameters) : void
### Overview
  The AddComponent method allows for Components to be added to an Entity during runtime. This class is often used to add components during the Entity constructor to ensure that an object has all the relevant components when it is created. The Second method mentioned in this documentation (AddComponents) is an extension of this method that allows multiple components to be added at once.
  
### Parameters
  * **T**: Represent the desired component to be added to the Entity  
  * **params**: The constructor parameters for creating the component described by **T**

### Example:
```cs
  Entity exampleEntity = new Entity(componentFactory).AddComponent<Name>("ViewableGravy");
```

## AddComponents(ComponentParameterList\<IComponent\> components) : void
### Overview
  AddComponents utilises the [ComponentParameterList] to add multiple components at once to the Entity. This is nice for consistent and aesthetic code although it is never necessary to use AddComponents over AddComponent if you do not wish. This function is likely to be used when initially creating the Entity and require many components to be added, while the AddComponent function is better used during the application to add individual components

### Parameters
  * **components**: represents a custom collection (ComponentParameterList) that allows for the use of the collection initialiser syntax

### Example:
```cs
public CustomExampleEntity(ComponentFactory componentFactory) : base(componentFactory)
{
    AddComponents(new ComponentParameterList<IComponent>()
    {
        new ComponentParameters<Name>("ViewableGravy"), //Name is a class Implementing IComponent
        ...
    });
}
```

## RemoveComponent\<T\>() : void
### Overview
  This method is called the same way as AddComponent although it will remove a component from the current Entity. this can be used during runtime to dynamically add or remove functionality to an Entity.

### Parameters
  * **T**: Represent the desired component to be added to the Entity

### Example:
```cs
  exampleEntity.RemoveComponent<Name>();
```

## ContainsComponent\<T\>() : Bool
### Overview
  This function should be used to confirm that an Entity has a component. It returns true if the component exists within the Entity and is one of the core features to ensure that you don't try to access a component that doesn't exist which would cause an Exception

### Parameters
  * **T**: Represents the component you wish to query the Entity for

### Example:
```cs
if(Player.ContainsComponent<Hunger>()) 
{
    Console.Log(Player.GetComponent<Hunger>().GetSatiation());
}
```

## GetComponent\<T\>() : T
### Overview
  The GetComponent function allows an application to retrieve a reference to a Component within an Entity, therefore allowing interactions with the entity. While the GetComponent function can be called with no checks, in an actual application it is good practice to first ensure that the component exists since your IDE will not be able to advise you as to whether it exists within the Entity at any given time.

### Parameters
  * **T**: The type of the component you wish to retrieve

### Example:
```cs
  Console.Log(Player.GetComponent<Hunger>().GetSatiation());
```

## 6. GetComponentNames() : IEnumerable\<string\>
### Overview
  The GetComponentNames function returns an IEnumerable of type string, allowing the application to get a list of components contained within an entity. This is useful for when you are interacting with an entity that you are unsure of it's components, perhaps due to it being casted to another type or because it is from another application. 

It is possible that this will be updated to be an IEnumerable\<Type\> in the future to avoid the use of strings as much as possible but for now this is the implementation.

### Parameters
  * Null

### Example:
  Presume, after querying the world, we have an Entity that we want to determine what information/interactions to give the player
```cs
var interactionType = relaventEntity.GetComponentNames();
if (interactionType.Contains("WorldDisplayName")) {
    var worldDisplayItem = relaventEntity.GetComponent<WorldDisplayName>().GetWorldDisplayInformation();
    Player.GetComponent<DisplayInformation>().UpdateDisplayInformation(worldDisplayItem);
} 
else if (...)
{
    ...
}
//etc.
```