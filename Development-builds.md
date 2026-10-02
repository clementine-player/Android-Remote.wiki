Every change to the app on `master` is built straight away, so you can try it before it's released. Releases come out on Mondays, when there's something new.

- **GitHub:** the latest development build is the newest [pre-release](https://github.com/clementine-player/Android-Remote/releases), named `dev-` and a number. Its APK has the same package and signature as the GitHub releases, so it installs over a release, and the next release installs over it. It can't update the F-Droid app, which F-Droid signs with its own key: uninstall that first.
- **Google Play:** join the app's [testing](https://play.google.com/apps/testing/org.clementine_player.remote), and Play keeps it on the latest development build. Google reviews each one first, which is usually quick.

Development builds may have bugs the releases don't. Please [report them](https://github.com/clementine-player/Android-Remote/issues).

How the builds and releases are made is in [RELEASING.md](https://github.com/clementine-player/Android-Remote/blob/master/RELEASING.md).
