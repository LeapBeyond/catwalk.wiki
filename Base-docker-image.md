Model server images are based on a `catwalk` base image, built from the `Dockerfile` in the root of this repo, tagged `catwalk`.
This image sets up the python environment including pre-installing the `catwalk` package.

## Building the base image

To build and push this image, use the following commands:

```bash
$ export CATWALK_VERSION=<version>
$ export DOCKER_REGISTRY=localhost:5000
$ export DOCKER_TAG=${DOCKER_REGISTRY}/catwalk:${CATWALK_VERSION}
$ docker build . -t ${DOCKER_TAG} && docker push ${DOCKER_TAG}
```

The <version> above should match the `catwalk` version (found with `catwalk --version`).

## Running the base image

The base image includes all the examples and serves the rng example model by default, providing an out-of-the-box example to play with.

```bash
$ docker run --rm -p 9090:9090 ${DOCKER_TAG}
```

You can serve any example model by setting the `MODEL_PATH` environment variable:

```bash
$ docker run --rm -p 9090:9090 --env MODEL_PATH=catwalk/example_models/batch ${DOCKER_TAG}
```