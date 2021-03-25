# Overview
  The ComponentParameterList is used in two scenarios. Firstly the scenario where you are adding dependencies to a RelationalComponent. It is used to add multiple components as dependencies at once. In a similar fashion, This class is used to add multiple components to an entity as well.

  The ComponentParameterList is very similar to a list but is specifically designed to take ComponentParameters and has certain functionality to work well with this framework. By behaving similarly to a list, this class allows you to inline add multiple parameters allowing for shorter more concise adding of components that is quite readable

# Methods
## Add\<U\>(ComponentParameters\<U\> incoming)
### Parameters
 * **incoming**: A ComponentParameters\<IComponent\> containing the information for constructing the component