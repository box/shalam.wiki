To get started with Shalam, first follow the [instructions](https://github.com/box/shalam#installation) to make sure Shalam is installed properly.

Once Shalam is installed on your computer, you're ready to get started.

## Converting images to sprites

Look through your CSS for rulesets that look similar to this:

```css
.my-class {
  background-image: url(/img/image.png);
  height: 120px;
  width: 120px;
}
```

To allow this ruleset to take advantage of Shalam, you'll want to change it to something like this:

```css
.my-class {
  height: 120px;
  -shalam-sprite: "/img/image.png" dest-size(120px 120px);
  width: 120px;
}
```

Shalam will only generate `background` declarations, so be sure that you consider the use of `background-size`, `background-repeat`, or any other declaration that can be represented by the `background` shorthand.


## Converting inline images to use Shalam

Most sites don't need to convert inline images to use sprites. This is because inline images are often quite large (usually photos), making it unnecessary (or even counterproductive) to sprite them. Some sites, though, may use many inline images where `background-image` should have been used instead. We can assume this was because of legacy code or some other developer.

To convert these inline images, it would be preferable to remove the `<img>` and apply the image with CSS to the parent. This may not be possible in some cases, like when the image is positioned with `display: inline` against flowing content. If that is the case, the simplest way to use shalam is to convert the image to a data URI and apply the sprite with CSS:

```html
<img src="data:image/gif;base64,R0lGODlhAQABAAD/ACwAAAAAAQABAAACADs=" height="120" width="120" class="my-great-image">
```

```css
.my-great-image {
  -shalam-sprite: "path/to/my/image.png" dest-size(120px 120px);
}
```


## Running Shalam

Call Shalam using your terminal:

```bash
shalam /path/to/source/css /path/to/source/images /path/to/final/output/image
```

For many projects, this may look like the following:

```bash
shalam static/css/ static/images/ static/images/sprite
```

Running this command will output the sprites at `static/images/sprite.png` and `static/images/sprite.compat.png`.
