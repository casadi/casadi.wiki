How to run travis locally?

In progress..

# Preliminaries

## Get the script that does .travis.yml -> shell
 * install travis
 * `git clone https://github.com/travis-ci/travis-build`
 * `ln -s /home/jgillis/programs/travis-build ~/.travis/travis-build`

## Install vagrant
 * Install vagrant from the official site (debian package has issues)

## Get the cookbook
 * `git clone https://github.com/travis-ci/travis-cookbooks`
 * `cd travis-cookbooks && git checkout 23bb455`  # the revision number is shown in the [travis build logs](https://travis-ci.org/casadi/binaries/builds/67508102#L15)

# Daily workflow
## Perform .travis.yml -> shell
 * go to the casadi git folder
 * Pick your build number e.g. 1058.3
 * `travis compile 1058.3 > ~/travis-cookbooks/build.sh`

## Let's test!
 * `vagrant up`
 * `vagrant ssh`
 * `sudo bash /vagrant/build.sh`

# Second attempt
 * `sudo apt-get install docker.io`
 * `sudo usermod -aG docker  myname`
 * https://github.com/DanielG/travis-run