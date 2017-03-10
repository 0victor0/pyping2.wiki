# Known Bugs:

+ on OSX, pyping2 may tell you /bin/sh can't find command ip. This is not a show-stopper.
+ pyping2 takes domains in the form of `www.<some URL>.com`. No `http[s]://` and no "`/`" at the end. Making this more robust is a planned feature.
+ If you prefer to [use a virtual environment](http://docs.python-guide.org/en/latest/dev/virtualenvs/), Anaconda does not play well with this. Use plain python instead.
+ hping3 requires `ctrl+z` when it hangs on hop.