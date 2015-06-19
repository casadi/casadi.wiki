How to run travis locally?


 * Install vagrant from the official site (debian package has issues)
 * `git clone https://github.com/travis-ci/travis-cookbooks`
 * `cd travis-cookbooks && git checkout 23bb455`  # the revision number is shown in the [travis build logs](https://travis-ci.org/casadi/binaries/builds/67508102#L15)
 * `vagrant up`
 * to be continued ...