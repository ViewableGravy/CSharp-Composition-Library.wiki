# Overview
  The ComponentParameters class is used as part of the ComponentParametersList class to add several components to an entity at once. If you are using the singular Entity.AddComponent function you don't need to use this class but when adding multiple components in the AddComponents function you should learn how to use this class to make it easier and more concise.

  The constructor for this container has two forms depending on whether it needs to be called dynamically or statically. Both simply allow for the storage of the Component type and its constructors parameters.

# Constructor
## ComponentParameters\<T\>(params object[] _parameters)
### Parameters
 *  **T**: The type of the component you wish to add
 *  **_parameters**: the constructor arguments for the component

## ComponentParameters(Type _type, params object[] _parameters)
### Parameters
 *  **_type**: The type of the component you wish to add
 *  **_parameters**: the constructor arguments for the component