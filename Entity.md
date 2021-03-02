# Overview:

The Entity class is one of the three main concepts within this library### ##  and allows the adding and usage of components within the application.

The Instantiated Entity object is able to add, retrieve and remove Components as the software requires allowing for much greater freedom in terms of what objects within the application can do.

The Entity class contains 6 public methods and 1 constructor that can be used to interact with the entities components

### 1. void AddComponent\<T\>(params)
  This method allows for components to be added to the Entity where T is the Components Name and params is the components constructor parameters. This means that you can add custom components that have any number of parameters and still add them conveniently to the Entity. It is recommended for now that you call this method in your Entities constructor although it is not strictly necessary

**Example:**
```cs
  Entity exampleEntity = new Entity(componentFactory).AddComponent<Name>("ViewableGravy");
```

### 2. void AddComponents(ComponentParameterList\<IComponent\> components)
  AddComponents functions identically to AddComponent except with a slightly modified syntax and allows an ComponentParameterList of IComponents

**Example:**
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

### 3. void RemoveComponent\<T\>()
  This functions the same as AddComponent excepts it removes an existing element.

### 4. bool ContainsComponent\<T\>()
  This function should be used to confirm that an Entity has a component. It returns true if the component exists within the Entity and is one of the core features to ensure that you don't try to access a component that doesn't exist

**Example:**
```cs
if(Player.ContainsComponent<Hunger>()) 
{
    Console.Log(Player.GetComponent<Hunger>().GetSatiation());
}
```
  The function "GetSatiation" on the component "Hunger" returns a string indicating the internal state of the Hunger component

### 5. T GetComponent\<T\>()
  As demonstrated in the previous example, allows an application to retrieve a reference to a specific component to use and modify.

### 6. IEnumerable\<string\> GetComponentNames()
  This is subject to change from string to Type although it allows you to retrieve a list of components within an entity. This can be useful when trying to determine how another component should interact with this one.

**Example:**
  Presume, after querying the world, we have an Entity that we want to determine what information/interactions to give the player
```cs
var interactionType = relaventEntity.GetComponentNames();
if (interactionType.Contains("WorldDisplayName")) {
    var worldDisplayItem = Burger.GetComponent<WorldDisplayName>().GetWorldDisplayInformation();
    Player.GetComponent<DisplayInformation>().UpdateDisplayInformation(worldDisplayItem);
} 
else if (...)
{
    ...
}
//etc.
```