The Entity class is one of the three main concepts within this framework and allows the adding and usage of components within the application.

The Instantiated Entity object is able to add, retrieve and remove Components as the software requires allowing for much greater freedom in terms of what objects within the application can do.

The Entity class contains 6 public methods and 1 constructor that can be used to interact with the entities components

### 1. AddComponent<T>(params)
  This method allows for components to be added to the Entity where T is the Components Name and params is the components constructor parameters. This means that you can add custom components that have any number of parameters and still add them conveniently to the Entity. It is recommended for now that you call this method in your Entities constructor although it is not strictly necessary

Example:
```cs
  Entity exampleEntity = new Entity(componentFactory).AddComponent<Name>("ViewableGravy");
```

### 2. AddComponents(ComponentParameterList<IComponent> components)
  AddComponents functions identically to AddComponent except with a slightly modified syntax and allows an ComponentParameterList of IComponents

Example:

```cs
public CustomExampleEntity(ComponentFactory componentFactory) : base(componentFactory)
{
    AddComponents(new ComponentParameterList<IComponent>()
    {
        new ComponentParameters<Name>("ViewableGravy"), //Name is a class Implementing IComponent
    });
}
```