# FAQ

### What is this project about?
This is the [Flipper family devices](https://flipperzero.one) companion app for Apple platforms.

### What platforms are supported?
We expect to support
* iOS / iPadOS 14 and later
* macOS 11 and later
* watchOS 7 and later

### Why is the minimum target is iOS 14? Can you support older versions?
By the time Flipper devices are available (February 2021) we expect most of the users will update their devices to iOS 14.  
We understand, some folks might have their reasons to stay on older iOS versions. At the same time, we don't want to put additional effort into backward compatibility and testing the app with different iOS versions. We are open to contributions adding backward compatibility. The main dependency we have right now is SwiftUI+Combine, which requires iOS 13.

### Did you consider to build cross-platform app using Flutter or React Native or another framework?
Yes, and we still want to build native apps. Several points justifying this decision:
* We would like to maximize usage of platform features.
* Features parity between platforms is not important for this project.
* The most part of the project is expected to be platform dependent, so it doesn't add much value to have some code shared across platforms.
* We expect to build a watchOS app, which is not supported by the most of cross-platform frameworks.

### How can I install the app on my device?
Right now the only way is to build and deploy on your device using Xcode.

### Can I contribute?
Absolutely, all contributions are welcome! You don't need to fill any forms or request access to contribute, iOS app repository is public.
* Check [all issues](https://github.com/Flipper-Zero/Flipper-iOS-App/issues) or filter by the [`help wanted`](https://github.com/Flipper-Zero/Flipper-iOS-App/issues?q=is%3Aissue+is%3Aopen+label%3A"help+wanted") tag. Feel free to comment and create new issues.
* Fork the project, try it out, make changes and submit pull requests.
* Review [open pull requests](https://github.com/Flipper-Zero/Flipper-iOS-App/pulls).
* Join discussions in [Discord](http://flipperzero.one/discord) and [forum](https://forum.flipperzero.one/c/mobile/14).
