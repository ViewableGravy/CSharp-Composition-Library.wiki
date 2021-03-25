# Overview
  The Relational Component Abstract class is one of the three core types of components within this library. This class extends the Component class and takes the same parameters as that class.

At a certain point it is likely that one component may have a dependency on another. For example, an entity having an "eating" component may require that same entity to have a "hunger" component. These sorts of dependencies can become difficult to manage but this class aims to enforce the relations that you as a developer choose to specify. The AddDependencies function allows you to add other components that a RelationalComponent relies on and when the component is added to an entity, that entity will automatically add any dependencies. There is also an Attribute to remove this automatic behaviour and require the components to still be manually added.

# Constructor
## protected RelationalComponent(Entity _owningEntity)
### Overview
  Takes the components owning entity and stores it within the protected variable "owningEntity" which can be used by extending classes

### Parameters
  * **_owningEntity**: A reference to the owning entity

### Example:
```cs
  public class Drinkable : Component
  {
      public Drinkable(Entity _owningEntity) : base(_owningEntity)
      {
          if (!_owningEntity.ContainsComponent<Name>())
              throw new Exception("Cannot Be drinkable if it doesn't have a name");
      }

      ... //other methods
  }
```

# Methods
## Protected AddDependencies(ComponentParameterList<IComponent> components)
### Overview
  Takes a ComponentParameterList with all the components that are dependencies for this component. This method can only be called from inside the extending class and therefore is recommended that it is called in the constructor (Although an extension method could be created to bypass this restriction).

### Parameters
  * **components**: ComponentParameterList of this components dependencies

### Example
```cs
  public class Cup : RelationalComponent
  {
      public Cup(Entity containingEntity) : base(containingEntity)
      {
          AddDependencies(new ComponentParameterList<IComponent>
          {
              new ComponentParameters<Container>(containingEntity),
              new ComponentParameters<Holdable>(containingEntity)
          });
      }
  }
```

## protected AddDependency<T>(params object[] parameters)
### Overview
  Similar to the AddDependencies method except it allows the standard method calling for a single dependency to be added, convenient for if you only have one dependency or if you prefer this syntax, or if you have logic determining if a dependency should be added

### Parameters
  * **T**: Type of object to be added as dependency
  * **parameters**: a list of constructor parameters for the component to be constructed

### Example
```cs
  public class Cup : RelationalComponent
  {
      public Cup(Entity containingEntity, bool ghostForm) : base(containingEntity)
      {
          AddDependency<Container>(containingEntity);
          if (!ghostForm)
            AddDependency<Holdable>(containingEntity);
          this.ghostForm = true;
      }
  }
```

# Attributes
## [ManuallyAddDependencies]
### Overview
  The ManuallyAddDependencies attribute stops entities from automatically adding this classes dependencies to themselves, this can be useful if you want full manual control over what is being added to an entity or if the dependencies may change during runtime but after this is added to the entity. 

  To be entirely honest I forgot my original reasoning for including this but it adds so little overhead that I figured I would keep it around