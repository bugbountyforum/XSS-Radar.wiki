# Home

![](https://user-images.githubusercontent.com/4115778/27097021-d8f2a73e-506a-11e7-8dd2-0ec615322516.png)

**XSS Radar** is a tool that detects parameters and fuzzes them for [cross-site scripting vulnerabilities](https://www.owasp.org/index.php/Cross-site_Scripting_(XSS)). It's also the first tool developed by the [Bug Bounty Forum](https://bugbountyforum.com) community!

## Resources

- [Bug Bounty Forum](https://bugbountyforum.com)
- [Twitter](https://twitter.com/bugbountyforum)
- Slack ([Invite](https://docs.google.com/forms/d/e/1FAIpQLSfGUA_x0PzcUyJ5gY0X7bYlpMbwomFq05dYIrSZdpRrElCleA/viewform))
- [Blog](https://bugbountyforum.com/blogs/)

## Installing

At present, we're only supporting the widely used **Google Chrome**. XSS Radar takes the form of a browser extension, so we hope to support Firefox in the future.

1. First, `git clone https://github.com/bugbountyforum/XSS-Radar`
2. Visit `chrome://extensions/`
3. Enable "Developer Mode" via the checkbox
4. Select "Load Unpacked Extension"
5. Finally, locate and select the inner `extension` folder

## Local Development

In "Developer Mode" you can make changes to XSS Radar and then see the result directly in Google Chrome.

Please visit [Google Chrome's Developer's Guide](https://developer.chrome.com/extensions/devguide) to help you get started.

## Usage

Visit a target page, open the extension and select **Fuzz!**

<img src="https://user-images.githubusercontent.com/4115778/27141364-df47a638-511f-11e7-8838-968e496a0d0f.png" alt="Screenshot of extension Fuzz window" height="500px" width="auto"/>

### Contexts and tests
We've developed contexts – and their respective tests – in a fully modular fashion. By doing so, we've made it easy to contribute new methodologies to Radar's Scanner module.

**Contexts** are found in `contexts.js` (inside `extension/src/payloads/`). Upon fuzzing, the Scanner searches for applicable contexts on the target and deploys the right payloads. For instance, link-based XSS bugs often rely on injection within the `href` attribute, so we've added a context which specifically matches against these:

```
{
    'type': 'a', // link/anchor type
    'matches': ['href'], // URI attribute
    'file': 'link.js' // payload file
}
```

**Tests** are found within the `playground` subdirectory. The XSS Playground contains a variety of cross-site scripting scenarios designed to support development and ensure Radar's effectiveness. At present, we test for classic vectors, JavaScript injection, tag breakouts, and templating vulnerabilities.

### Payloads
We've integrated the following reflected payload classes. These can be found in <a href="https://github.com/bugbountyforum/XSS-Radar/tree/master/extension/src/payloads">extension/src/payloads</a>.

* AngularJS [template injection](http://blog.portswigger.net/2016/01/xss-without-html-client-side-template.html)
    * All versions with a vulnerable Expression Sandbox are supported
* Link-based URIs
* Script injections 
* Generic tag strings

## Contributors

XSS Radar is a Bug Bounty Forum project with the following contributors. It's community-driven, and we truly appreciate your contributions!

Ibram Marzouk
Anshuman Bhartiya
Rafal Janicki
Jack Cable
Filipe Reis
gradius
Olivier beg
Yasin Soliman

## Contributing to XSS Radar

### Issues, suggestions and pull requests

* XSS Radar is a community-driven project, and we truly appreciate contributions!
* If raising an issue, we ask that you please:
  * fill out the issue template
  * describe what you did and what you expected
  * provide console output and screenshots, if possible.

### Getting involved

* If you're a Bug Bounty Forum member, please drop @smiegles a DM.
* If not, feel free to get in touch via Twitter!