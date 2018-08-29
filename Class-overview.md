# Overview of main classes

At this page you can know about main working classes which make up the core of the library: [`IModel`](https://github.com/robot-lab/tinkoff-optimization-of-procurement/wiki/Class-overview/#imodel-source), [`IParser`](https://github.com/robot-lab/tinkoff-optimization-of-procurement/wiki/Class-overview/#iparser-source), [`IMetric`](https://github.com/robot-lab/tinkoff-optimization-of-procurement/wiki/Class-overview/#imetric-source), [`Tester`](https://github.com/robot-lab/tinkoff-optimization-of-procurement/wiki/Class-overview/#tester-source), [`ConfigParser`](https://github.com/robot-lab/tinkoff-optimization-of-procurement/wiki/Class-overview/#configparser-source) and connecting all these classes [`Shell`](https://github.com/robot-lab/tinkoff-optimization-of-procurement/wiki/Class-overview/#shell-source).

NOTE! During this page I use examples with function signatures. If signature does not have `->` then function return nothing (`None` in Python).

## IModel [[source](https://github.com/robot-lab/tinkoff-optimization-of-procurement/blob/master/mlalgorithms/models/model.py)]

This abstract class provides interface for all model classes. They should contains 2 methods:

- `train(samples: list, labels: list, **kwargs)`
- `predict(samples: list, **kwargs) -> list`

First method get two lists with samples and labels for this samples and should use it for training model.

Second method get only one list with samples and should predict results and return list with predictions.

If you want only to use some existing model with your own parameters you need to create class and pass to parent constructor instance of model object. Also we have simple implementation of `IModel` interface as `SimpleModel` and you can use `train` and `predict` methods from this class:

```python
class MyModel(SimpleModel):

	def __init__(self, **kwargs):
		super().__init__(SomeMoodel(**kwargs))

```

Remember that `Shell` class can get parameters from `ConfigParser` and pass them to your model constructor. That's why constructor must contains `**kwargs` in signature. And if you call `train` or `predict` methods from `SimpleModel` would be called.

Example of input data for both methods (using tinkoff cafe challenge data):

```python
samples = [
    [1, 17, 1],
    [2, 17, 1],
    ...
]  # same format for both methods

labels = [
    [0, 1, 0, 0, 2, 0, ... 0],  # 566 values
    [0, 0, 3, 1, 0, 0, ... 0],  # 566 values
    ...
]
```

There are some default models which we use in data analyses.

## IParser [[source](https://github.com/robot-lab/tinkoff-optimization-of-procurement/blob/master/mlalgorithms/parsers/parser.py)]

This abstract class provides interface for all parser classes. They must contains at least 7 methods:

- `to_interim_label(label)`
- `to_final_label(interim_label)`
- `parse_train_data(filepath_or_buffer)`
- `parse_test_data(filepath_or_buffer)`
- `get_train_data()`
- `get_validation_data()`
- `get_test_data()`

This methods should used for parsing input data and processing them. Also `get_*` methods used to provide data for model. Our library has `SimpleParser` which is not subclass of `IParser` but provides some useful basic methods for parsing.

There are some default parsers which we use in data analyses.

NOTE! Now we mixed interface with some additional task-specific abstract methods but we have plans to refactoring this pack of classes.

## IMetric [[source](https://github.com/robot-lab/tinkoff-optimization-of-procurement/blob/master/mlalgorithms/tester.py)]

This abstract class provides interface for all metric classes. They must contains at least 1 methods:

- `test(validation_labels: list, predictions: list, **kwargs): -> float`

Test method calculates metric value.

ATTENTION! If you want to write own constructor for your metric, you need to take one `float` parameter `border` which must be in `[0.0, 1.0]` and re-throw it to parent constructor:

```python
def __init__(self, border):
    super().__init__(border)
    ...
```

## Tester [[source](https://github.com/robot-lab/tinkoff-optimization-of-procurement/blob/master/mlalgorithms/tester.py)]

This class provides methods for testing and taking quality control of your models predictions. Class does not contain any methods for calculating metrics. But it can use subclasses of `IMetric` class.

Class contains only 2 methods:

- `test(validation_labels: list, predictions: list, **kwargs) -> float`
- `quality_control(validation_labels: list, predictions: list) -> bool`

Test method calls metric method which calculates value. Another method compares this value with border which defines by user in config file.

## ConfigParser [[source](https://github.com/robot-lab/tinkoff-optimization-of-procurement/blob/master/mlalgorithms/parsers/config_parsers.py)]

First of all, this class is not subclass of `IParser`. It used to parsed config file for models, other data parsers and Shell.

Class get file name or `dict` as input parameter for constructor and used it for extracting all configuration parameters. If there is no required parameter, it throw `KeyError` or `ValueError`.

Now we can briefly watch structure of config file:

```json
  "selected_model": "SelectedModelClass",
  "models":
  {
    "ModelClass1":
    {
      "model_module_name": "mlalgorithms.models.model_module1",
      "model_name": "",

      "model_params":
      {

      }
    },

    "ModelClass2":
    {
      "model_module_name": "mlalgorithms.models.model_module2",

      "model_params":
      {

      }
    }
  },

  "selected_parser": "SelectedParserClass",
  "parsers":
  {
    "ParserClass1":
    {
      "parser_module_name": "mlalgorithms.parsers.parser_module1",

      "parser_params":
      {

      }
    },

    "ParserClass2":
    {
      "parser_module_name": "mlalgorithms.parsers.parser_module2",

      "parser_params":
      {

      }
    }
  },

  "selected_metric": "selected_metric_name",
  "tester_params":
  {

  },

  "metrics":
  {
    "metric_1": "MetricClass1",
    "metric_2": "MetricClass2"
  },

  "debug": false
}
```

Required parameters:

- `selected_model`
- `models` (with at least one model)
- `selected_parser`
- `parsers` (with at least one parser)
- `selected_metric`
- `tester_params`
- `metrics` (with at least one metric)
- `debug`

Parameters for models and parsers pass to their constructors with support of the `Shell`.

## Shell [[source](https://github.com/robot-lab/tinkoff-optimization-of-procurement/blob/master/mlalgorithms/shell.py)]

Now time for serious talks! This is main worker class in our library.

Firstly, shell can load and save models. That's why its constructor can take existing model name and load model from file. Also shell can take parsed json dict if you do not want to load json config from file.

In constructor shell initializes all main classes such as config parsers, tester, parsers and models.

Shell has methods:

- `is_debug(flag_name) -> bool`
- `train(filepath_or_buffer)`
- `predict(filepath_or_buffer_set, filepath_or_buffer_menu)`
- `test() -> (float, float)`
- `output(output_filename)`
- `load_model(filename)`
- `save_model(filename)`

`is_debug` used to get status of debug flag in the library.

`train` method passes files to parser and take formatted data from it, then this data pass to model class. Can pass to model training and validation set if user specify proportion flag for parser in config.

`predict` method works similar to `train`. Also save predictions data from model.

`test` method calls tester `test` method to calculate metric value and return it. If there are no data to test method returns `tuple` with `None`s.

`output` method formats predicts data and save them to file. If there are no data to output method does nothing.

`load_model` and `save_model` method used to load from file and save to file (thanks, cap!) model.

Here is the simplest example of execution:

```python
sh = Shell()
sh.train(train_set_filename)
test_result, quality = sh.test()
sh.save_model(output_model_name)
sh.predict(test_set_filename, menu_filename)
sh.output(output_filename)
```

NOTE! Now we mixed interface with some additional task-specific abstract methods but we have plans to refactoring this class and separate third-party logic.
