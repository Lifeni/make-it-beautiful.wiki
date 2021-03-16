### Why not support the Firefox browser?

Because the core function provided by this extension is included in the Firefox.

### Why is there no search function?

Because the search that comes with the browser (<kbd>Ctrl</kbd> + <kbd>F</kbd>) is good enough for most needs.

### Which languages are supported for code highlighting?

See: [queryFileType.ts](https://github.com/Lifeni/make-it-beautiful/blob/master/src/utils/queryFileType.ts).

### Why does the save button not appear on some pages?

Due to the Content Security Policy (CSP), some sites cannot trigger the save dialog, so you need to save manually (use <kbd>Ctrl</kbd> + <kbd>S</kbd> or right-click menu to save).

For sites where the save button does not appear see [queryCSPDomain.ts](https://github.com/Lifeni/make-it-beautiful/blob/master/src/utils/queryCSPDomain.ts).