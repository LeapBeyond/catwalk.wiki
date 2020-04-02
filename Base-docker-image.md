Model server images are based on a `catwalk` base image, built from the `Dockerfile` in the root of this repo, tagged `catwalk`.
This image sets up the python environment including pre-installing the `catwalk` package.

## Building the base image

To build and push this image, use the following commands:

```bash
$ source .env
$ docker build . -t ${DOCKER_TAG} && docker push ${DOCKER_TAG}
```
You should see `Successfully built` and `Successfully tagged` messages at the end. 
In rare cases, a `Connection refused` error will return, see `Troubleshooting` to resolve that.  

## Running the base image

The base image includes all the examples and serves the rng example model by default, providing an out-of-the-box example to play with.

```bash
$ docker run --rm -p 9090:9090 ${DOCKER_TAG}
```

You can serve any example model by setting the `MODEL_PATH` environment variable:

```bash
$ docker run --rm -p 9090:9090 --env MODEL_PATH=catwalk/example_models/batch ${DOCKER_TAG}
```
You should see `INFO in app: Initialised model` at the end. 
Error messages such as `400 Invalid POST data` and `404 Model not found` are expected during testing, and will not impact the initialisation step.  

## Disabling the model tests

By default, the `catwalk serve` command will run the `test-model` and `test-server` tests before starting up. This has the advantage that a server will not start unless the tests pass, but can also slow startup time, especially if  your model provides a lot of test cases.

To disable the tests, simply set `RUN_TESTS=false`.

```bash
$ docker run --rm -p 9090:9090 --env RUN_TESTS=false ${DOCKER_TAG}
```