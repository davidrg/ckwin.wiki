Kermit 95s support for hyperlinks predates the defacto-standard [OSC 8 escape sequence](https://gist.github.com/egmontkob/eb114294efbcd5adb1944c9f3cb5feda). As a result, OSC 8 is not currently supported (see: [#123](https://github.com/davidrg/ckwin/issues/123)).

Kermit 95s own (quite similar) hyperlink escape sequence is documented in ctlseqs.html, but briefly:
* Start a DCS string with `\eP1+m` (for a URL) or `\eP2+m` (for a UNC path)
* Follow with the URL in quotes
* End with the DCS string terminator: `\e\\` (ESC \)
* Output the link text
* Terminate the link with `\eP0+m\e\\` (ESC P 0 + m ESC \)

Examples:
* `printf 'Look, some text!\n\eP1+m"http://www.google.com"\e\\This is a link to a website\eP0+m\e\\\n This is not a hyperlink\n'`
* `printf 'Look, some text!\n\eP2+m"\\\\10.0.1.53\\shared"\e\\This is a link to a UNC path\eP0+m\e\\\n This is not a hyperlink\n'`
