The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
Here's the log file for step 'commit': 
```
Upon execvpe ~/helpers/stablebranchcommit.sh ['~/helpers/stablebranchcommit.sh'] in environment id 140357115450416
:Traceback (most recent call last):
File "/home/casadibot/env/lib/python2.6/site-packages/Twisted-12.0.0-py2.6-linux-x86_64.egg/twisted/internet/process.py", line 414, in _fork
executable, args, environment)
File "/home/casadibot/env/lib/python2.6/site-packages/Twisted-12.0.0-py2.6-linux-x86_64.egg/twisted/internet/process.py", line 460, in _execChild
os.execvpe(executable, args, environment)
File "/home/casadibot/env/lib/python2.6/os.py", line 353, in execvpe
_execvpe(file, args, env)
File "/home/casadibot/env/lib/python2.6/os.py", line 368, in _execvpe
func(file, *argrest)
OSError: [Errno 2] No such file or directory

