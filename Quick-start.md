1. Install catwalk either from source or via `pip install catwalk` (#TODO: put catwalk on PyPI)
2. Implement a `model.py` and `model.yml` following [the correct interface](https://github.com/LeapBeyond/catwalk/wiki/Models), or use one of the example models in `example_models`.
3. Test your model with `catwalk test-model` and `catwalk test-server`.
4. Serve your model with `catwalk serve --debug`.
5. (Optional) Build a model server image with `catwalk build-prep` and `catwalk build`.
6. (Optional) Test the built image with `catwalk test-image`.
7. (Optional) Deploy with `catwalk deploy-prep` and `docker-compose up`.