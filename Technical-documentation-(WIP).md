# General architecture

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
This includes various abstractions used throughout the application (ie: views, process, data, etc.). These abstraction are grouped in "layers" (ie: `medProcessLayer`, `medGuiLayer` etc.). several layers can be found in one library if there is dependences between them. Implementations of those abstraction can be accessed dynamically via a dedicated factory and comes from a plugin or directly by the application. 
See the [plugins](#plugins) section for more details.
Other class used in both plugins and the application, but not loaded dynamically are also present. It is the case for all class deriving from [`medAbstractParameter`](#parameter) for example.

* `app`
contains the `main` function and the creation of the main widget composing the application. 
It is linked and use the header of the libraries inside `src`.
see the [application architecture](#application architecture) section for more details

* `src-plugins`
contains a bunch of plugins embedded by default in the public version of medInria.

# Application architecture<a name="application architecture"></a>
[[shem_med.png]]

* `medMainWindow`
* `medAbstractArea`<a name="medAbstractArea"></a>
* `medAbstractWorkspace`
* `medStatusBar`

# Plugins<a name="plugins"></a>

Each abstraction of concept that we want dynamically loadable in medInria are provided via a "layer" which regroup all the concept of a generic theme. For example the layer [`medProcessLayer`](#process) regroup all the different kind of process used in medInria (medAbstractSubtractImagesProcess, medAbstractErosionProcess, etc.)
Those layers are accessible via a lib (for example `medCore`) in a dedecated folder located in src.

Eexample let's say that we want to add the concept of [`medAbstractArea`](#medAbstractArea). It's a GUI element, so it will be provided by the `medGui` layer in the `medCore` library

In addition `medAbstractArea` class, we have a class for the plugin itself `medAbstractAreaPlugin` that will have a concrete implementation for each plugin that specialize medAbstractArea. 
There is also tow other classes `medAbstractAreaPluginManager` that will have the role to load the plugin at the start-up of the application and `medAbstractAreaPluginFactory` that will have the role to return a `medAbstractArea*` of a concrete implementation defined in a plugin. The implementation is classically choosen from one (or many) identifier (a `QString`)
The layer also give utility function to access the plugin manager and launch the initialization and to access the factory. Those function are keep in namespaces. For example to access the `medAbstractAreaPluginFactory`: 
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

The utility function of the layer are in the `medGuiLayer` files and the `medAbstractAreaPluginManager` `medAbstractAreaPluginFactory` classes are defined in the `medAbstractAreaPlugin` files.


Now let's say that we want to make a plugin to provide a new `medFooArea` derived from `medAbstractArea`.
It just need a class for `medFooArea` and a class for `medFooAreaPlugin` which inherits from `medAbstractAreaPlugin`. This class will have to implement the initialize method which basically just record the `medFooArea` type to the `medAbstractAreaPluginFactory`. In other words it will add an entry to a map of the factory where a function pointer that return an instance of `medFooArea` is associated to an identifier.

ex:
```c++
void medFooAreaPlugin::initialize(void)
{
    medGuiLayer::area::pluginFactory().record("medFooArea",
                                              medFooAreaCreator);
}
```
Here is what the plugin will look likes on the file system:

```
medFooArea
├── CMakeLists.txt
├── medFooArea.cpp
├── medFooArea.h
├── medFooAreaPlugin.cpp
├── medFooAreaPlugin.h
└── medFooAreaPlugin.json
```
The `json` file is used by `Qt` during the loading of the plugin. It contains some information on the plugin like its name, a version number, a list of dependences etc.

The last step is to used the plugin in the application. To do it, it first need to load and initialise the plugins of all the needed layers. This is made at the start-up of the application in `void medApplication::initialize()`: 

```c++
void medApplication::initialize()
{

   [...]

    // gui layer:
    // medGuiLayer::area::pluginManager().setVerboseLoading(true);
    medGuiLayer::area::pluginManager().initialize(pathToThePluginLocation);
}
```

After that, whenever you want to get an instance of `medFooArea` in the application you can use the factory:
```c++
    medAbstractArea* fooArea = medGuiLayer::area::pluginFactory().create("medFooArea");
```

The list of all the type knowns by the factory is accessible via `QStringList medAbstractAreaPluginFactory::keys()`

# Views
### Interactors
### Navigators
# Parameters<a name="parameter"></a>
# Data
# Process<a name="process"></a>