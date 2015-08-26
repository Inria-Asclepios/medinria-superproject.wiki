# general architecture

you will find the folowwing folder in the medInria sources.
```
├── app
├── cmake
├── doc
├── src
├── src-plugins
└── utils
```

* `src`
contains a bunch of libraries providing all what is needed by both plugins and application.
This includes various abstractions used throughout the application (ie: views, process, data, etc.). These abstraction are grouped in "layers" (ie: `medProcessLayer`, `medGuiLayer` etc.). several layers can be found in one library if there is dependences between them. Implementations of those abstraction can be accessed dynamically via a dedicated factory and comes from a plugin or directly by the application. See the [plugins](#plugins) section for more details
Other class used in both plugins and the application, but loaded dynamically are also present, it is the case for all class deriving from `medAbstractParameter` for example.

* `app`
contains the `main` function and the creation of the main widget composing the application. 
It link and use the header of the libraries inside `src`.
see the [application architecture](#application architecture) section for more details

* `src-plugins`
contains a bunch of plugins embedded by default in the public version of medInria.

# application architecture<a name="application architecture"></a>
[[shem_med.png]]

* `medMainWindow`
* `medAbstractArea`<a name="medAbstractArea"></a>
* `medAbstractWorkspace`
* `medStatusBar`

# plugins<a name="plugins"></a>

Each abstraction of concept that we want dynamically loadable in medInria are provided via a "layer" which regroup all the concept of a generic theme. For example the layer [`medProcessLayer`](#process) regroup all the different kind of process used in medInria (medAbstractSubtractImagesProcess, medAbstractErosionProcess, etc.)
Those layers are accessible via a lib (for example `medCore`) in a dedecated folder located in src.

Eexample let's say that we want to add the concept of [`medAbstractArea`](#medAbstractArea). It's a GUI element, so it will be provided by the `medGui` layer in the `medCore` library

In addition `medAbstractArea` class, we have a class for the plugin itself `medAbstractAreaPlugin` that will have a concrete implementation for each plugin that specialize medAbstractArea. 
There is also tow other classes `medAbstractAreaPluginManager` that will have the role to load the plugin at the start-up of the application and `medAbstractAreaPluginFactory` that will have the role to return a `medAbstractArea*` of a concrete implementation defined in a plugin. The implementation is classically choosen from one (or many) identifier (a `QString`)
The layer also give utility function to access the plugin manager and launch the initialization and to access the factory  those function are keep in namespaces. For example to access the `medAbstractAreaPluginFactory`: 
```c++
medGuiLayer::area::pluginFactory()
```

Finally here is what it look likes on the file system:

```
src
├── CMakeLists.txt
├── medCore
│   ├── CMakeLists.txt
│   ├── gui
│   │   ├── area
│   │   │   ├── medAbstractArea.cpp
│   │   │   ├── medAbstractArea.h
│   │   │   ├── medAbstractAreaPlugin.cpp
│   │   │   └── medAbstractAreaPlugin.h
│   │   ├── medGuiLayer.cpp
│   │   ├── medGuiLayer.h
```

The utility function of the layer are in the `medGuiLayer` files and the `medAbstractAreaPluginManager` `medAbstractAreaPluginFactory` classes are defined in the `medAbstractAreaPlugin` files

# views
# interactors
# navigators
# data
# parameters
# process<a name="process"></a>