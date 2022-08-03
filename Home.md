This wiki contains explanations of the parameters and functionalities used in the currently implemented energy system. In addition, the main sources of the model parameters are mentioned and motivated.

The repository has the following folder structure:
* `\.spinetoolbox`: the project files used by SpineToolbox.
* `\model-data`: contains all data imported by the model.
* `\plotting`: some basic functions for plotting the output of the exporter in SpineToolbox.

The focus of this wiki lies mainly on the data in `model-data`. The structure of the data as well as the respective sources are explained in [[Model Data]].

SpineOpt uses several basic building blocks. We distinguish between _model object classes_ and _system object classes_. The _model object classes_ are mostly general model parameters (model duration, temporal resolution, etc.) as well as parameters regarding investment optimization. They are roughly explained in [[General Model Parameters | Model Data#General Model Parameters]].

The _system object classes_ of our model consist of _nodes_ (balancing energy flows), _connections_ (transport flows between nodes), _units_ (e.g. power plants) and _commodities_ (e.g. electricity, water, etc.). They are explained in [[Energy System]].

Some helpful notes as well as several approaches to improve and extend the model in the future can be found in [[Notes and Improvements]].