#### Table of contents

- [Why did I write this extension?](#why-did-i-write-this-extension)
- [Where to download?](#where-to-download)
- [Which languages are supported for code highlighting?](#which-languages-are-supported-for-code-highlighting)
- [Why does the save button not appear on some pages?](#why-does-the-save-button-not-appear-on-some-pages)
- [Why is there no search function?](#why-is-there-no-search-function)
- [Why not support the Firefox browser?](#why-not-support-the-firefox-browser)
- [Why are there two versions of manifest files, v2 and v3?](#why-are-there-two-versions-of-manifest-files-v2-and-v3)

#### Why did I write this extension?

When writing a front-end/back-end project, I often use a browser to view the data returned by an API (I know there's Postman, I'm just too lazy to use it), and very often the data returned is JSON, but it's not formatted and all the characters are crammed together, making it hard to read.

I have also used other similar extensions, such as [tulios/json-viewer](https://github.com/tulios/json-viewer), but most of them do not look good, it just so happens that I also want to make a browser extension to try, so I made such an extension.

#### Where to download?

For Microsoft Edge, you can search for `Make It Beautiful` directly in the app store or [click here to download](https://microsoftedge.microsoft.com/addons/detail/make-it-beautiful/jjgkadobhgomjcppaojffnlooknkkodd).

For Chrome and other Chromium browsers, you can go to [Release](https://github.com/Lifeni/make-it-beautiful/releases) to download the zip file for installation.

#### Which languages are supported for code highlighting?

For a list of supported languages see: [queryFileType.ts](https://github.com/Lifeni/make-it-beautiful/blob/master/src/utils/queryFileType.ts).

If you want to add other languages supported by CodeMirror, you can let me know via Issue or by submitting a PR.

#### Why does the save button not appear on some pages?

Due to the Content Security Policy (CSP), some sites do not trigger the save dialog, so you need to save manually (for Windows users, use <kbd>Ctrl</kbd> <kbd>S</kbd> or the right-click menu and select Save As).

In addition, due to the limitation of CSP, it may not be possible to save the temporarily edited file (manually saved unmodified file), but the text copy function is not affected, so you can copy it and save it manually.

For sites where the save button does not appear see [queryCSPDomain.ts](https://github.com/Lifeni/make-it-beautiful/blob/master/src/utils/queryCSPDomain.ts).

#### Why is there no search function?

Because the search that comes with the browser (<kbd>Ctrl</kbd> <kbd>F</kbd>) is good enough for most needs.

#### Why not support the Firefox browser?

Because the core function provided by this extension is included in the Firefox.

#### Why are there two versions of manifest files, v2 and v3?

v3 is the next version of the Chromium extension platform, but it seems that the Microsoft Edge extension store does not support v3, so the project provides the v2 version of the manifest for the Microsoft Edge extension store.

There is no difference in functionality between the v3 and v2 versions of the extension, so if you don't know which version to download, then download the v2 version.
