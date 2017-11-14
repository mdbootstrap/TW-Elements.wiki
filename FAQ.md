# FAQ

### How can I change the appearance of the scrollbars?
The appearance of the scrollbars are independent of JavaScript, but depends on stylesheet. You can freely change the stylesheet as you want. It is highly recommended to use `.scss` instead of `.css`. After modifying `.scss`, please run `gulp build` to build `.css` and `.min.css` files.

### How can I make the scrollbars always visible?
The reason why it's hidden by default is that `opacity: 0` is used. Please change all references of it to `opacity: 0.6`. If using `.scss`, modify the line `@include opacity(0)` to `@include opacity(0.6)` in the `scrollbar-rail-default` mixin and run `gulp build` to build `.css` and `.min.css` files.

If you're not willing to modify the CSS files but would like to make it always visible, please add following lines anywhere after `perfect-scrollbar.css` is loaded.

```css
.ps-container > .ps-scrollbar-x-rail,
.ps-container > .ps-scrollbar-y-rail {
  opacity: 0.6;
}
```

Also, [an example code](https://github.com/noraesae/perfect-scrollbar/blob/master/examples/always-visible.html) may be helpful to see how to achieve it.

### Scrollbar doesn't show until being scrolled.
The main reason of this problem is a timing issue. It means that the content is filled after the scrollbar is initialised, usually because of AJAX or another module's asynchronous action. Please check if the content is fully loaded before the scrollbar is initialised. If the content is updated after the initialisation, please call `$('...').perfectScrollbar('update')` to update the geometry of the scrollbars.

### Scrollbar isn't loaded well.
There could be several reasons for this issue. Please check if the plugin is loaded well with a browser inspector tool.

One suggestion is to watch your task runners. Some plugin like [bower_concat](https://github.com/sapegin/grunt-bower-concat) may causes the problem. Please refer to [an issue](https://github.com/noraesae/perfect-scrollbar/issues/362) concerning the case.

### Scrolling children inside perfect-scrollbar

You can natively scroll children inside `perfect-scrollbar` with the mouse-wheel. If a child can be scrolled, it will be scrolled as usual. If the child should always consume regardless of its overflow, please add a class `ps__child--consume`.

### Error: `perfect_scrollbar_*.default` is not a constructor

perfect-scrollbar provides 2 types of export, one for CommonJS and the other for ES modules. They are specified in `main` and `module` fields in `package.json`, and any build system should tell which script to use. If the error occurs, it may be a build-tool issue. The error can be workarounded with any of followings:

```js
import * as PerfectScrollbar from 'perfect-scrollbar';
const PerfectScrollbar = require('perfect-scrollbar');
```