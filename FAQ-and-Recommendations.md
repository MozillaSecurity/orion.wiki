### Manually re-build images

#### Locally

In order to send tasks to Travis CI from the CLI you need to obtain a token first. Either by running:

```bash
travis login --org | --com
travis token --org | --com
```

Or by visiting: https://travis-ci.org/profile or https://travis-ci.com/profile respectively.

Next, go and open up the `.travis.yml` file and make your modifications. If you only want to rebuild `FuzzOS`, go to the `scripts` section, remove the line with the build task for `/services` and save. Then run the following command:

```bash
python3 ./monorepo.py -ci travis-api -token <token>
```

If you are using a `pro` account attach `-pro` and if your repository is not `mozillasecurity/orion` use the `-repo` parameter to specify your own repository. You can also use your own `.travis.yml` configuration by using the `-conf` parameter.

### Debug with Travis CI

You can obtain the individual Docker image identifier [here](https://docs.travis-ci.com/user/common-build-problems/#running-a-container-based-docker-image-locally).

```bash
docker run --name travis -dit travisci/ci-garnet:packer-1515445631-7dfb2e1 /sbin/init
docker exec -it travis bash -li
su - travis
git clone https://github.com/mozillasecurity/XXX
```

or

```bash
docker run -it travisci/ci-<LANGUAGE> /bin/bash
su - travis
```

### Checkout GitHub releases without API token

1. You have an image in which `rg` is available

```bash
# shellcheck disable=SC1090
source ~/.common.sh
```

```bash
LATEST_VERSION=$(get_latest_github_release "owner/repo-name")
```

2. You have an image in which "rg" is not available

```bash
LATEST_VERSION=$( \
    curl -sL "https://github.com/<owner/repo-name>/releases/latest" \
    | grep -o 'tag/[v.0-9]*' \
    | awk -F/ '{print $2}' \
    )
```

In both cases you can then download the latest released version with:

```bash
retry curl -LO "https://github.com/<owner/repo-name>/releases/download/$LATEST_VERSION/<archive>.<extension>"
```

The content of `archive.extension` can be obtained from the GitHub release page.

### Play with FuzzOS inside the browser

"Play With Docker" is a project sponsored by Docker Inc.

- Browse to [Play With Docker](https://labs.play-with-docker.com)
- Login with your Docker account.
- Press `ADD NEW INSTANCE` and enter `docker run --rm -it mozillasecurity/fuzzos`

You can upload files via drag 'n' drop or optionally login via SSH.
It is also possible to let PWD point to your `docker-compose` configuration and setup a swarm. Example:
`https://labs.play-with-docker.com/?stack=https://raw.githubusercontent.com/XYZ/docker-compose.yml`

Keep in mind that this is only for testing purpose and to read their motd.

### Exit traps

Example use case: Disabling AWS EC2 Pools in FuzzManager

`source ~/.common.sh` contains the function `disable-ec2-pool` which needs the instance id as parameter. You can create a trap EXIT function to make sure this call is guranteed even if the scripts aborts due to errors. See [setup.sh](https://github.com/MozillaSecurity/orion/blob/master/services/libfuzzer/setup.sh#L8) for LibFuzzer.

### Data

#### Purge useless data

Images which inherit from FuzzOS can call `$HOME/.bin/cleanup.sh` (defined in `recipe/cleanup.sh` of FuzzOS) after installation routines of i.e `apt-get` to trigger some common cleanup routines.


#### Copy files from an image to the host

```
docker create --name foo -it IMAGE_NAME
docker cp foo:/src/ /dst/
docker rm -fv foo
```
