We basically follow the model in http://nvie.com/posts/a-successful-git-branching-model/, with one adaption:

There is an additional perpetual branch `tested`, which receives automatic merges from `develop`.
Release branches come are treated separately by the testerbot.

Other resources that explain the model:
http://vimeo.com/16018419
http://jeffkreeftmeijer.com/2010/why-arent-you-using-git-flow/

Delopers are encouraged to use [git flow](https://github.com/nvie/gitflow) using all the provided defaults.

GitHub provides SVN access:

```
svn co https://github.com/casadi/casadi/branches/develop casadi
```
```
svn co https://github.com/casadi/casadi/tags/1.5.1 casadi
```