## Overview
  The IComponent Interface is one of the two primary components in this library

The IComponent Interface should be inherited by components that do not require a reference to their owning Entity. For use cases where you do not require interactions with other components It is recommended to implement this interface since it will still allow objects to be utilised inside an Entity. 

## Use cases
### Simple storage of information about the Entity
  The following example shows how one would give an entity a name and allow it to be retrieved by something else in the program. This could be extended to have other information about the entity such as a description.
```cs
  public class Name : IComponent
    {
        private string name;
        public string GetName { get => name; set => name = value; }
        public Name(string _name)
        {
            GetName = _name;
        }
    }
```

### Component that will never need to interact with another entity but provides useful logic
  Consider a calculator. While this scenario is not necessarily useful since the math library exists, if you have common logic across multiple components, you can abstract it to a separate component that those components can reference. In this case a simple QuickMath component can be created and elsewhere in the entity, if a component requires that logic, it can query the entity for it. This could also store a state to form a state machine potentially

```cs
  public class QuickMath : IComponent
  {
      public int Add(int a, int b)
      {
          return a + b;
      }
  }
```

## Future considerations
  Since it is possible you only want the components functionality in a single entity without allowing it to be accessed by other parts of the program, potentially a parameter could exist to determine if the class should be made public outside of the parent entity or whether it should be a private field.
