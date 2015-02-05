## Systems

From [merriam-webster](http://www.merriam-webster.com/dictionary/system), a system is

> a group of related parts that move or work together

Creating software is the process of building and managing systems. 

# Runtime State

Systems and their components contain stateful data and processes that contain information about and act according to their environment. Managing runtime state is often the crux of creating complex systems, where many processes require access to data contained in other parts of the system. By isolating runtime state into *components*, state can be management with greater control. In web development, runtime state might include, api authentication credentials, connections to databases, or information about connected clients. 

# Components

From [merriam-webster](http://www.merriam-webster.com/dictionary/system), a component is

> one of the parts of something (such as a system or mixture) : an important piece of something

# Dependencies

Within systems, processes often use data or capabilities from other parts of the system. We define these relationships as *dependencies*. By defining a dependency graph for a system, components can isolate the subsystem that they depend on to function. 

# Component Interactions

Systems rarely exist in static states. Components can define behaviors or *methods*, that other components can utilize to perform whatever functions are needed within the system. In web development, these might include calls to external apis, quering and saving to a database, or sending data to connected clients. 

# Component Library

Stuart Sierra's [component library](https://github.com/stuartsierra/component) provides structure to application systems by defining a semantic for expressing components and their dependency graphs. For a more detailed explanation, please see the component documentation. 

For more about writing components, please see the [Components](../wiki/Components) wiki.
