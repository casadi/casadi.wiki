Layout of the continuous integration infrastructure.

A first set of tests is in `.travis.yml` and `appveyor.yml` of casadi/casadi repo.
These tests build, but do not publish stuff. The tests can however generate two types of commits: a code-generation commit and a documentation-generation commit.

A second set of tests is in casadi/binaries repo; each branch of that repo represents a logically grouped set of builds with the purpose of producing, uploading and testing binaries.

The glue that binds these together is twofold:
  - ['quick' build of casadi/casadi](https://github.com/casadi/casadi/blob/develop/.travis.yml#L158) triggers a commit to the ['run' branch of casadi/binaries](https://github.com/casadi/binaries/tree/run)
  - 'run' branch build [commits to all other active branches](https://github.com/casadi/binaries/blob/run/.travis.yml#L17-L20) in casadi/binaries

Both sets of tests depend on [helper functionality from casadi/testbot](https://github.com/casadi/testbot/tree/master/helpers) and [encrypted dependency builds from jgillis/restricted](https://github.com/jgillis/restricted/releases/tag/perpetual). The builds in jgillis/restricted, in turn, get built by the [recipes in casadi/testbot](https://github.com/casadi/testbot/tree/master/recipes).








How to run travis locally?

 * `sudo apt-get install docker.io`
 * `sudo usermod -aG docker  myname`
 * `git clone https://github.com/DanielG/travis-run`
 * export PATH=$PATH:~/travis-run
 * got to the casadi source directory
 * `travis-run create`
 * `travis-run`