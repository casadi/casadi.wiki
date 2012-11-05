We basically follow the model in http://nvie.com/posts/a-successful-git-branching-model/, with one adaption:

There is an additional perpetual branch `tested`, which receives automatic merges from `develop`.
Release branches come are treated separately by the testerbot.

Other resources that explain the model:
http://vimeo.com/16018419
http://jeffkreeftmeijer.com/2010/why-arent-you-using-git-flow/

Delopers are encouraged to ues `git flow init` as explained here http://jeffkreeftmeijer.com/2010/why-arent-you-using-git-flow/ using all the provided defaults.
