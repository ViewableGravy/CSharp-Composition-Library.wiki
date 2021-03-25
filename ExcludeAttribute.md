# Overview
  The Exclude Attribute is used solely on Components. Its purpose is to exclude specific components from being included in the list of create-able components of the ComponentFactory. This only takes effect when adding Assemblies to the Component factory and not when adding individual components. 

  The reason that this is not taken into account when manually adding components is because unless you are working on a small demo application it is likely that you are adding assemblies rather than individual components. Because of this it is simple enough to comment out an adding of a component to the factory if it is individual, whereas if you wanted to exclude an attribute from an assembly without this attribute you would have to either write logic yourself or manually add every component you plan on using which could be a large quantity

# Affected Classes
## All Components
  All components are affected by this class although it is ignored in the aforementioned overview 