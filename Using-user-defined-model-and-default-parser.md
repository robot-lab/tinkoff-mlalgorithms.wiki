## Usage examples

Library `mlalgorithms` provides built-in facades for popular algorithms and default parsers. You can find  description in the section [Class overview](https://github.com/robot-lab/tinkoff-optimization-of-procurement/wiki/Class-overview). To switch between built-in algorithms and parsers, use the configuration file named [`ml_config.json`](https://github.com/robot-lab/tinkoff-optimization-of-procurement/blob/master/mlalgorithms/ml_config.json).

Sometimes it may be necessary to use non-standard solutions. The library gives you the opportunity to write and use your own parsers and models.

## Use case

- Inherit from class [IModel](https://github.com/robot-lab/tinkoff-optimization-of-procurement/wiki/Class-overview#imodel-source). Implement the necessary methods.
- Make sure that one of the standard parsers fits your model.
- Then you can use this [insinstruction](https://github.com/robot-lab/tinkoff-optimization-of-procurement/wiki/Using-default-model-and-default-parser) for working with your model.