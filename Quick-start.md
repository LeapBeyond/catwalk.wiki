## Setup
This project uses [tox](https://tox.readthedocs.io/) to specify tests and environments.

To develop the module, setup a venv and install it in "editable" mode.

This can be done with `tox`:
```bash
$ tox --devenv catwalk-venv
```
Or with pip in an existing venv:
```bash
(catwalk-venv) $ pip install --editable .
```
Running the tests

The test suite can be simply run with tox:
```bash
$ tox
```
## Simple start
1. Install catwalk either from source or via `pip install catwalk` (#TODO: put catwalk on PyPI)
2. Implement a `model.py` and `model.yml` by either:
    * following [the correct interface](https://github.com/LeapBeyond/catwalk/wiki/Building-your-own-model);
    * following the [sklearn tutorial](https://github.com/LeapBeyond/catwalk/tree/master/tutorials/sklearn), or;
    * using one of the [example models](https://github.com/LeapBeyond/catwalk/tree/master/example_models).
3. Test your model with `catwalk test-model` and `catwalk test-server`.
4. Serve your model with `catwalk serve --debug`.
5. (Optional) Build a model server image with `catwalk build-prep` and `catwalk build`.
6. (Optional) Test the built image with `catwalk test-image`.
7. (Optional) Deploy with `catwalk deploy-prep` and `docker-compose up`.