A model can be built into a dockerized container, which is achieved the `build` commands.

```bash
$ catwalk build-prep --model-path /path/to/your/model
$ catwalk build --model-path /path/to/your/model
```

The first step (`build-prep`) generates the Dockerfile for the model to be wrapped in, whereas the second step performs the docker build and push.

## Testing the built image

One you have a model wrapped in a server image, you can test it locally with the `test-image` command.

```bash
$ catwalk test-image --model-path /path/to/your/model
```

This test will start the docker container and send it some requests.