# Overview
  The Component Abstract class is one of the three core types of components within this library. Unlike the IComponent Interface, which simply allows a component to be used within an entity, this class has a constructor that takes the owning entity as a parameter. 

Due to the nature of "Components", It is likely that they will require a reference to their owning entity so that they can interact with other components or data within the entity appropriately. Because of how often this occurs, this class exists to have a reference to that entity. If you component does not require a reference to the owningEntity then the IComponent Interface should be used

# Constructor
## Component(Entity _owningEntity)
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