# Usage examples

Library `mlalgorithms` provides built-in facades for popular algorithms and default parsers. You can find  description in the section [Class overview](https://github.com/robot-lab/tinkoff-optimization-of-procurement/wiki/Class-overview). To switch between built-in algorithms and parsers, use the configuration file named [`ml_config.json`](https://github.com/robot-lab/tinkoff-optimization-of-procurement/blob/master/mlalgorithms/ml_config.json).

## Use case

- To install the package, clone the repository in your project.
- Now you can configure the library by selecting the required algorithm, parser and metric. 
[Here is](https://github.com/robot-lab/tinkoff-optimization-of-procurement/wiki/Class-overview#configparser-source) how to configure the configuration file.
- Import class Shell from `mlalgorithms.shell` and create his instance.
Shell's constructor can take existing model name and load model from file. Also shell can take parsed json dict if you do not want to load json config from file.
- Call the method `train` to training your model.
- If you want to get qiality metric of your model, you can use method `test`, which return result of training and metric.
- Save your model, calling method `save_model`. 
- Use method `predict`, passing names of test file and menu file.
- Save result of prediction, calling `output` method.

## Example

```python
sh = Shell()
sh.train(train_set_filename)
test_result, quality = sh.test()
sh.save_model(output_model_name)
sh.predict(test_set_filename, menu_filename)
sh.output(output_filename)
```