## Overview
  The IComponent Interface is one of the two primary components in this library

The IComponent Interface should be inherited by components that do not require a reference to their owning Entity. For use cases where you do not require interactions with other components It is recommended to implement this interface since it will still allow objects to be utilised inside an Entity. 

### Use cases
  Simple storage of information about the Entity

  The following example shows how one would give an entity a name and allow it to be retrieved by something else in the program. This could be extended to have other information about the entity such as a description.
```cs
  public class Name : IComponent 
  {
      public string name;
      public Name(string _name) {
          name = _name;
      }
  }
```
