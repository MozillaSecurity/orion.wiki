In order to let TravisCI build an image from your Dockerfile you must run the following steps:

1) Create a directory `mynewservice` with the Dockerfile and optional recipes - preferably in a sub-folder named `recipes`.
2) **Recommended**: Build the image locally and verify it passes the linting tests of your recipes, Dockerfile and passes the container tests which you provided for your container.
3) Add your new service to the `env.matrix` in the [.travis.yml](https://github.com/MozillaSecurity/orion/blob/master/.travis.yml#L42)

```yaml
env:
  global:
    - DOCKER_ORG=mozillasecurity
    [...]
  matrix:
    - IMAGE=services/linter
    - IMAGE=services/mynewservice  <---
```
4) Push to GitHub
5) Check the build [status](https://travis-ci.org/MozillaSecurity/orion/). If it successfully passed you can download your image via `docker pull mozillasecurity/mynewservice`.
