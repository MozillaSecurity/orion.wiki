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