## Overview
  The component factory is a fundamental concept of this library and is used to create components for an entity. While the developer must decide whether to create a single factory or multiple for specific areas of the program, the primary design is to create one factory that is passed to every new entity that is created. The methods for creating components are the public methods for the entity and the logic for controlling the factory and creating components is abstracted so the program itself should never have to manually interact with the factory other than constructing it and passing it to entities.

## Constructor
...

## Future Expansion
  Make the factory handle asynchronous requests to create objects so that it does not become a bottleneck.