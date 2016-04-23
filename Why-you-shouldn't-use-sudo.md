# Why you shouldn't use sudo

Unless you know what you're doing, the system installed Python interpreters
should remain pristine and only contain packages that were installed via the
OS's package manager (read: *not pip*).  `sudo` in front of `pip install`
should make you cringe any time it's recommended.

Some distros use separate locations for system packages and user packages, but
the potential to mess things up is increased when you use `sudo`.  On distros
that don't make a distinction between system and user packages, it's possible
to upgrade system packages with `sudo pip install -U`.  Or the reverse could
happen and you'll downgrade packages installed with `pip`.  There is also the
issue of non-Python system packages that may require the specific versions of
Python packages that were built for the distro.  The point is, you will have
two package managers competing to decide what's new or old.

A very common example of what can go wrong: `sudo pip install --upgrade pip`.
[It is a problem many Python developers encounter][broken-pip].  This problem
occurs more than it should and renders all Python programs installed in the
system bin directories to be broken.

If you can't honestly say that you know how Python packages are laid out or
what your system's Python dependencies are, and enjoy having a stable,
error-free Python installation, leave the system Python installations alone.

[broken-pip]: https://www.google.com/search?q=sudo+pip+broken+after+upgrade


[[Return to the index|Home]]
