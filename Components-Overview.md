## Preface
  If you have not read the full Composition-Library overview, I suggest you read that first as most of the information required to understand components is handled there.

## Introducing Components
  A component is one of the three fundamental building blocks of this library. In this library, a component provides the functionality and storage of an entity. Normally in object oriented programming, the object contains functions and the storage of data, but an entity is designed to only be able to store components. Therefore this allows much greater flexibility in code reuse ability and modularity but with an increase in complexity for smaller code bases.

There are two main types of components, firstly the type that does not require access to the containing entity or other components within the entity (IComponent), and one that does (Component). These are discussed in further detail in sub files

Components are created by a ComponentFactory object and should only be stores inside of an entity. Although this does not specifically have to happen, It would not make sense to store them anywhere else. 

The [Entity](https://github.com/ViewableGravy/CSharp-Composition-Library/wiki/Entity) Class provides several public methods for adding, removing and interacting with components. 

## Future Advancements
### Further Restrictions
  Allow of a way of specifying exactly what components are allow to call a components functions to limit the ability to write bad code