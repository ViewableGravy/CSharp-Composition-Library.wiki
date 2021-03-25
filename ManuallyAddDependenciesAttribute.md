# Overview
  The ManuallyAddDependendencies Attribute can be used specifically on either on an Entity class or a RelationalComponent. This Attribute changes the way that RelationalComponents are handled by an Entity as well as their dependencies.

## Affecting Classes
### RelationalComponent
  If this attribute is added to a RelationalComponent, it will tell any entity that the component is being added to, not to automatically include any dependencies specified within the component. These should still manually be added but the Entity will not automatically do it for you. For more information on dependencies in a RelationalComponent, click [Here](https://github.com/ViewableGravy/CSharp-Composition-Library/wiki/Relational-Components)

### Entity
  When this attribute is applied to an Entity, any RelationalComponent added to that entity, will not automatically have it's dependencies added. These dependencies should still be manually added but will not be automatically done.