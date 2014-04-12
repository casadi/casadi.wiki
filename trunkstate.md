The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [c32c4684efa37831badcb536831f60678266d591](https://github.com/casadi/casadi/commit/c32c4684efa37831badcb536831f60678266d591), changelist fc8091b, 8bfdda9, 6ecc881, c359837, 7138834, c7eb7f3, 5fb839d, da5a01d, 31b404e, 003848e, c32c468. 
 Here's the log file for step 'publish': 
```
Releasing as version  1.9.0+145.c32c468
official? False
Traceback (most recent call last):
  File "/home/casadibot/testbot/helpers/publish_doc.py", line 58, in <module>
    for line in fileinput.input("api/html/search/search.js", inplace = True):
  File "/usr/lib/python2.7/fileinput.py", line 252, in next
    line = self.readline()
  File "/usr/lib/python2.7/fileinput.py", line 321, in readline
    os.rename(self._filename, self._backupfilename)
OSError: [Errno 2] No such file or directory

```
