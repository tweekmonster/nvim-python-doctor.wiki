The main advantages of using Python in plugins is that it enables them to
have access to network sockets, and perform long-running or expensive
operations in the background without freezing the Vim UI.  This is the reason
it is commonly used with completion plugins.

Vim plugins are able to execute Python code when Vim is compiled with `+python`
or `+python3` support.  However, default system installations of Vim that are
compiled with Python versions that are considered to be the stable version for
the OS at the time of its release, which usually meant Python 2.6 or 2.7 until
recently.  Additionally, Vim could only be compiled with one version of Python.
Re-compiling Vim to include newer versions is a non-trivial task and it would
put an undue burden on users if plugins required Python 3 since Python 2 is
still very common in mainstream Vim builds.

Neovim resolves these limitations by providing a bridge to your system's Python
installations.  It requires a [Python package][python-client] to be installed,
which still puts a burdern on the user, but it is arguably easier than
re-compiling Vim from source.

Using the [python client][python-client], Neovim is able to support both
versions of Python simultaniously.  In most cases, you will only need to setup
Python 3.  But, if you're using a plugin that specifically requires Python 2,
you can easily enable it without issue.

See also: [[Does the Python version matter?]]


[[Return to the index|Home]]

[python-client]: https://pypi.python.org/pypi/neovim
