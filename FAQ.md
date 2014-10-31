# FAQ

### How can I change the appearance of the scrollbars?
The appearance of the scrollbars are independent of JavaScript, but depends on stylesheet. You can freely change the stylesheet as you want. It is highly recommended to use `.scss` instead of `.css`. After modifying `.scss`, please run `grunt build` to build `.css` and `.min.css` files.

### How can I make the scrollbars always visible?
The reason why it's hidden by default is that `opacity: 0` is used. Please change all references of it to `opacity: 0.6`. If using `.scss`, modify the line `@include opacity(0)` to `@include opacity(0.6)` in the `scrollbar-rail-default` mixin and run `grunt build` to build `.css` and `.min.css` files.

### Scrollbar doesn't show until being scrolled.
The main reason of this problem is a timing issue. It means that the content is filled after the scrollbar is initialised, usually because of AJAX or another module's asynchronous action. Please check if the content is fully loaded before the scrollbar is initialised. If the content is updated after the initialisation, please call `$('...').perfectScrollbar('update')` to update the geometry of the scrollbars.