When running Shalam, it's often useful to have the raw image assets in a separate repository. This makes it easier for designers to manipulate assets without depending on developers. It can also help to keep the main repository size small.

This feature enables Shalam to pull image assets (used in the `-shalam-sprite` declaration) from a Git repository rather than from a directory within the project.

To use this feature, simply pass the Git URI as the image path:

```bash
shalam css/marketing/ git@github.com:mattbasta/my-webapp-assets.git img/marketing/sprite
```

The repository that's passed will be cloned to a temporary directory.

This feature is compatible with [Package Support](Package-Support). Simply set the `"img"` member of an instruction to the Git URI.

Note that if a repository fails to clone (due to permissions, connection issues, disk space, etc.) the current command or instruction will be skipped. Other instructions in a package will still be executed, if possible.