To integrate catwalk into a CI/CD pipeline, first install the `catwalk` package on your build machine, then configure the following steps in the pipeline:

1. Test model (`catwalk test-model --model-path /path/to/model`)
1. Test server (`catwalk test-server --model-path /path/to/model`)
1. Build prep (`catwalk build-prep --model-path /path/to/model`)
1. Build (`catwalk build --model-path /path/to/model`)
1. (optional) Test image (`catwalk test-image --model-path /path/to/model`)

In order for the CI/CD pipeline to function correctly, the build machine will need:
- python 3.7 and pip;
- internet access;
- docker build access;
- docker push credentials for the registry.
