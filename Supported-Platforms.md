You will find on this page the list of the supported browsers.
If you want us to support a new browser / userscript manager, please file an issue.

1. Basically operating systems do not make differences.
2. If you are using a derived browser that uses its own version number, please convert it back to the official one.

***
* Google Chrome
    * 32+
        * [TamperMonkey]
        * [ViolentMonkey for Chromium]
* Mozilla Firefox
    * 30+
        * [GreaseMonkey 2.0+]
    * 29
        * [GreaseMonkey 1.15]
    * 25~28
        * [GreaseMonkey 1.15]
        * have to turn on `dom.promise.enabled` in `about:config`
        * `Promise` had a [bug](https://bugzil.la/939906) (e.g. `TypeError: Not enough arguments to Promise.resolve`) in Gecko 25~27, please consider to install [this script][FalsePromise] to fix the bug.
    * 24
        * [GreaseMonkey 1.15]
        * have to turn on `dom.future.enabled` in `about:config`
* Opera
    * 28+
        * [ViolentMonkey for Opera]
* Safari
    * 8+
        * [TamperMonkey Safari]
* Midori
    * All versions
        * [User scripts and styles]

[TamperMonkey]: https://chrome.google.com/webstore/detail/dhdgffkkebhmkfjojejmpbldmpobfkfo
[TamperMonkey Safari]: https://safari.tampermonkey.net/tampermonkey.safariextz
[ViolentMonkey for Opera]: https://addons.opera.com/en/extensions/details/violent-monkey/
[ViolentMonkey for Chromium]: https://chrome.google.com/webstore/detail/violent-monkey/jinjaccalgkegednnccohejagnlnfdag
[GreaseMonkey 1.15]: https://addons.mozilla.org/firefox/addon/greasemonkey/versions/1.15.1-signed
[GreaseMonkey 2.0+]: https://addons.mozilla.org/firefox/addon/greasemonkey/
[FalsePromise]: https://github.com/legnaleurc/falsepromise
[User scripts and styles]: http://midori-browser.org/faqs/#user_scripts_and_styles