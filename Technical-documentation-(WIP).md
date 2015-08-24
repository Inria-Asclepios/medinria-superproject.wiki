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
contains a bunch of libraries bringing all what is needed by both plugins and application.
This includes various abstractions used throughout the application (ie: views, process, data, etc.) these abstraction are grouped in layers (ie: medProcessLayer, medGuiLayer etc.). Implementations of those abstraction can be accessed dynamically via a dedicated factory and comes from a plugin or directly by the application. See the [plugins](#plugins) section for more details
Other class used in both plugins and the application, but loaded dynamically are also present, it is the case for all class deriving from medAbstractParameter for example.

* `app`
contains the `main` function and the creation of the main widget composing the application. 
It link and use the header of the libraries inside `src`.
see the [application architecture](#application architecture) section for more details

* `src-plugins`
contains a bunch of plugins embedded by default in the public version of medInria.

# application architecture<a name="application architecture"></a>
[[shem_med.png]]

# plugins<a name="plugins"></a>
# views
# interactors
# navigators
# data
# parameters
# process