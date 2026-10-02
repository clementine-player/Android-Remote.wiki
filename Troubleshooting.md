## The app doesn't find Clementine

- Check that Clementine's network remote is on (*Tools → Preferences → Network Remote → Use a network remote control*), and that Clementine is running.
- Your phone and computer must be on the same network. Discovery doesn't cross VPNs, guest Wi-Fi networks or separate subnets.
- Connect by address instead: enter one of the addresses Clementine's Network Remote page lists, under **Or enter its address**.
- On Android 17 and later, the app needs the **Nearby devices** permission. If you refused it, allow it in the app's settings (Android's *Settings → Apps → Clementine Remote → Permissions*).

## "Could not reach host"

- Check the address, and that the app's port (*Settings → Connection → Port*) is Clementine's (5500 unless changed).
- A firewall on your computer may block Clementine's port. Allow incoming TCP connections on it.
- Over a VPN or from another network, turn off *Only allow connections from the local network* in Clementine. Clementine closes connections from addresses outside the local network without a word.
- Some Wi-Fi networks (public or guest ones, typically) don't let devices talk to each other.

## It asks for an authentication code, or says the code is wrong

Clementine's *Require authentication code* is on. Enter the code shown on Clementine's Network Remote page.

## "Please update Clementine!"

Clementine Remote needs Clementine 1.3 or later: [download Clementine](https://www.clementine-player.org/downloads).

## Downloads don't work

- "Download forbidden": turn on *Allow downloads* on Clementine's Network Remote page.
- "Download only on wifi allowed": connect to Wi-Fi, or turn off *Settings → Downloads → WiFi only*.

## The phone isn't offered under "Play on"

Turn on *Allow playing on remote devices* on Clementine's Network Remote page (older versions of Clementine don't have it), and *Settings → Advanced → Let Clementine play on this phone* in the app.

## The app disconnects in the background

Turn on *Settings → Advanced → Keep CPU alive*. Some phones also stop apps in the background to save battery: let Clementine Remote run unrestricted in Android's battery settings.

## Still stuck?

[Open an issue](https://github.com/clementine-player/Android-Remote/issues), with your Android and Clementine versions, and how you connect.
