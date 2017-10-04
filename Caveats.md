Here are known caveats of perfect-scrollbar. They are basically difficult or nearly impossible to implement and make stable. They may not be implemented in the future, although contributions are welcomed. If the features here are really needed, please consider using browser-native scroll. Turning the plugin off for specific browsers is also absolutely recommended.

- Not work well in `body`, `textarea`, `iframe`, flexbox or any other unusual HTML container
- Some kind of scrolls are not emulated, such as select-and-drag, middle-click and search
- As some performance-critical events are listened and handled, there will be some warnings displayed.
    - `Scroll-linked effects` warning in Firefox
    - `Passive event violation` warning in Chrome
- Scroll will not work when `<select>` is focused in non-Webkit browsers.
    - https://github.com/utatti/perfect-scrollbar/blob/next/src/handlers/mouse-wheel.js#L74
- Scrollbars are jumpy in IE11
    - It's because of IE bug concerning synchronous update on scroll properties
- Scroll anchoring is not supported