## How to manually re-build images

#### Locally

In order to send tasks to Travis CI from the CLI you need to obtain a token first. Either by running:

```
travis login --org | --com
travis token --org | --com
```

Or by visiting: https://travis-ci.org/profile or https://travis-ci.com/profile respectively.

Next, go and open up the `.travis.yml` file and make your modifications. If you only want to rebuild `FuzzOS`, go to the `scripts` section, remove the line with the build task for `/services` and save. Then run the following command:

```
python3 ./monorepo.py -ci travis-api -token <token>
```

If you are using a `pro` account attach `-pro` and if your repository is not `mozillasecurity/orion` use the `-repo` parameter to specify your own repository. You can also use your own `.travis.yml` configuration by using the `-conf` parameter.


## How to debug with Travis CI

You can obtain the individual Docker image identifier [here](https://docs.travis-ci.com/user/common-build-problems/#running-a-container-based-docker-image-locally).
```
docker run --name travis -dit travisci/ci-garnet:packer-1512502276-986baf0 /sbin/init
docker exec -it travis bash -li
su - travis
git clone https://github.com/mozillasecurity/XXX
```

or

```
docker run -it travisci/ci-<LANGUAGE> /bin/bash
su - travis
```