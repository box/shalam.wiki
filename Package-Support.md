If you have multiple sets of sprites in a project, it can become difficult to manage individual Shalam commands. One option is to add these commands to a `Makefile`:

```make
shalam:
	shalam css/admin img/admin img/admin/sprite
	shalam css/user-pages img img/sprite
	shalam css/marketing img/marketing img/marketing/sprite
```

Keeping track of this is not ideal. Instead, Shalam supports the use of a field in `package.json`:

```json
{
  "name": "my-webapp",
  "version": "0.1.2",
  "description": "A web application",
  "author": "Matt Basta",
  "license": "BSD",
  "devDependencies": {
    "shalam": "1.0.x"
  },
  "shalam": [
    {
        "css": "css/admin",
        "img": "img/admin",
        "sprite": "img/admin/sprite"
    },
    {
        "css": "css/user-pages",
        "img": "img/user-pages",
        "sprite": "img/sprite"
    },
    {
        "css": "css/marketing",
        "img": "img/marketing",
        "sprite": "img/marketing/sprite"
    }
  ]
}
```

A `shalam` member is added to the root of any `package.json` file as an array. When `shalam --package` is run from any path within a project containing a package.json file, each instruction within the `shalam` member is executed.


### Versioning

Additionally, a `shalamVersion` member may be added to `package.json`. It uses [semantic versioning](http://semver.org/) syntax. Defining this value will cause versions of Shalam that do not satisfy the provided requirement to quit with an exit code of `1`.

```json

{
  "name": "my-webapp",
  "version": "0.1.2",
  "devDependencies": {
    "shalam": "1.0.x"
  },
  "shalamVersion": ">=1.0.2",
  "shalam": [
    {
        "css": "css/admin",
        "img": "img/admin",
        "sprite": "img/admin/sprite"
    }
  ]
}
```


## Projects without `package.json`

For projects without a `package.json` file, a file named `shalam.json` can be used instead:

```json
[
  {
    "css": "css/admin",
    "img": "img/admin",
    "sprite": "img/admin/sprite"
  },
  {
    "css": "css/user-pages",
    "img": "img/user-pages",
    "sprite": "img/sprite"
  },
  {
    "css": "css/marketing",
    "img": "img/marketing",
    "sprite": "img/marketing/sprite"
  }
]
```

The file is a JSON array containing the same items as the `shalam` member used in `package.json`.

If both a `shalam.json` and `package.json` file exist in a project, the `package.json` file is preferred, even if it does not contain a `shalam` member. This is done to discourage the creation of a separate JSON file in the project root if possible.