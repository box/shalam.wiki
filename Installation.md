## Installation

### Mac OS X

First, you'll need to make sure that your system is ready. If you're running
OS X, you'll need Cairo installed. Cairo depends on XQuartz. You'll want to
download and install XQuartz from here:

https://xquartz.macosforge.org/landing/

Then install Cairo and pkgconfig with [Homebrew](http://brew.sh):

```bash
brew install cairo pkgconfig
npm install -g shalam
```

If you get an error about `xcb-shm`, try running the following before running
`npm install`:

```bash
export PKG_CONFIG_PATH=/opt/X11/lib/pkgconfig
```

### Linux

If you'd like to use Shalam on Linux, you can run a similar set of commands:

```bash
yum install cairo cairo-devel cairomm-devel libjpeg-turbo-devel pango pango-devel pangomm pangomm-devel giflib-devel

npm install -g shalam
```

### Windows

Windows support is currently not available. You may find success, however, after [installing node-canvas manually](https://github.com/Automattic/node-canvas/wiki/Installation---Windows). Patches to add or improve Windows support are welcome.
