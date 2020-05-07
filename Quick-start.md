A great first step is to take a look at the tutorial:

* [catwalk tutorial](https://github.com/LeapBeyond/catwalk/tree/master/tutorials/sklearn)

Here you will find a jupyter notebook called [catwalk_sklearn_tutorial.ipynb](https://github.com/LeapBeyond/catwalk/blob/master/tutorials/sklearn/catwalk_sklearn_tutorial.ipynb) to walk you through the process of learning how to use catwalk.

## Quick start

To get thrown into the deep end and start using catwalk, you can follow the below steps:

1. Install catwalk either from source or via `pip install lb-catwalk`
2. Implement a `model.py` and `model.yml` by either:
    * following the [sklearn tutorial](https://github.com/LeapBeyond/catwalk/tree/master/tutorials/sklearn), or;
    * using one of the [example models](https://github.com/LeapBeyond/catwalk/tree/master/example_models), or;
    * following [the correct interface](https://github.com/LeapBeyond/catwalk/wiki/Building-your-own-model).
3. Test your model with `catwalk test-model` and `catwalk test-server`.
4. Serve your model with `catwalk serve --debug`.
5. (Optional) Build a model server image with `catwalk build-prep` and `catwalk build`.
6. (Optional) Test the built image with `catwalk test-image`.
7. (Optional) Deploy with `catwalk deploy-prep` and `docker-compose up`.