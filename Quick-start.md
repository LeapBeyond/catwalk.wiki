A great first step is to take a look at the tutorial:

* [catwalk tutorial](https://github.com/LeapBeyond/catwalk/tree/master/tutorials/sklearn)

Here you will find a jupyter notebook called [catwalk_sklearn_tutorial.ipynb](https://github.com/LeapBeyond/catwalk/blob/master/tutorials/sklearn/catwalk_sklearn_tutorial.ipynb) to walk you through the process of learning how to use catwalk.

## Quick start

To start using catwalk, you can follow the below steps:

1. Install catwalk with `pip install lb-catwalk`
2. Implement an example `model.py`

```python
class Model(object):
    """See https://github.com/LeapBeyond/catwalk/blob/master/tutorials/sklearn/model.py for """
    def __init__(self, path="."):
        with open(join(path, "model.pkl"), "rb") as fp:
            model_artifact = pickle.load(fp)
        self._model = model_artifact["model"]
        self._X_test = model_artifact["X_test"]
        self._y_test = model_artifact["y_test"]

    def load_test_data(self, path=".") -> (list, list):
        return [{"X": self._X_test.tolist()}], [{"y": self._y_test.tolist()}]

    def predict(self, X) -> dict:
        return {"y": self._model.predict(X["X"]).tolist()}
```

The full version is available at https://github.com/LeapBeyond/catwalk/blob/master/tutorials/sklearn/model.py

3. Download the pickled model weights: https://github.com/LeapBeyond/catwalk/raw/master/tutorials/sklearn/model.pkl

4. Implement a `model.yml`:

```yaml
name: "catwalk-sklearn-tutorial"
version: "0.1.0"

contact:
  name: "Example Author"
  email: "example@example.com"

schema:
  input:
    type: object
    properties:
        X:
            type: array
            items:
                type: array
                items:
                    type: number
  output:
    type: object
    properties:
        y:
            type: array
            items:
                type: number
```

Also available at https://github.com/LeapBeyond/catwalk/blob/master/tutorials/sklearn/model.yml

5. Test your model and the server with `catwalk test-model` and `catwalk test-server`.
6. Serve your model with `catwalk serve --debug`.
7. (Optional) Build a model server image with `catwalk build-prep` and `catwalk build`.
8. (Optional) Test the built image with `catwalk test-image`.
9. (Optional) Deploy with `catwalk deploy-prep` and `docker-compose up`.