Installing a plugin that supports Neovim's Remote Plugin feature requires an
extra step before the plugin becomes fully functional:

```vim
:UpdateRemotePlugins
```

The reason plugins don't run this command automatically is that the effects of
this command won't be evident until you restart Neovim.  It's best to type the
command intentionally and restart Neovim after you've installed a plugin that
has instructed you to do so.

More information can be found in [Neovim's documentation][neovim-doc]


[[Return to the index|Home]]

[neovim-doc]: https://neovim.io/doc/user/remote_plugin.html#remote-plugin-manifest
