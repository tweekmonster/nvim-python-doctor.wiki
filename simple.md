# Simple Installation

If you do light Python development, or the extent of your Python use is limited
to Neovim, the basic installation instructions will be sufficient.

`:h nvim-python` suggests the use of `sudo pip install neovim` for system-wide
availability.  It's an acceptable solution if you are certain that your Python
environment will be unaffected.  Read the following section before you consider
using `sudo`: [[Why you shouldn't use sudo|sudo-pip]]

It is recommended to use the `--user` flag when installing the `neovim`
package:

```shell
pip2 install --user neovim
pip3 install --user neovim
```

The `--user` flag installs `neovim` in a directory within your home directory.
The limitation with this is that every user account on the system will need to
perform this step.  You can confirm the location and that your environment
permits user packages by running: `python -m site`

By default, Neovim will look for `python` and `python3` in your `$PATH`.  If
you have a non-standard installation of python, you may need to help Neovim
find them by setting the following variables in your `init.vim` file.

```vim
let g:python_host_prog = '/full/path/to/neovim2/bin/python'
let g:python3_host_prog = '/full/path/to/neovim3/bin/python'
```

[[Return to the index|Home]]
