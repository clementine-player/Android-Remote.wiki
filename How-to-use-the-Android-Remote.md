## 1. Turn on Clementine's network remote

Clementine Remote needs Clementine 1.3 or later. Its network remote is off by default: in Clementine, open **Tools → Preferences → Network Remote**.

- **Use a network remote control**: turn this on.
- **Port**: 5500 unless you change it. If you do, change it in the app too (*Settings → Connection → Port*).
- **Only allow connections from the local network**: Clementine accepts only phones on your own network (private addresses such as 192.168.x.x, 10.x.x.x and 172.16–31.x.x). Leave it on unless you connect another way, over a VPN for example.
- **Require authentication code**: optional. If you turn it on, the app asks for the code when it connects.
- **Allow downloads**: needed to download songs to your phone.
- **Allow playing on remote devices**: needed to play Clementine's music on your phone (see below). Older versions of Clementine don't have it.

The page also lists your computer's addresses, under "Enter one of these addresses in the app to connect to Clementine".

## 2. Install the app

- **[F-Droid](https://f-droid.org/packages/de.qspool.clementineremote/)**
- **[Google Play](https://play.google.com/apps/testing/org.clementine_player.remote)**: in open testing for now. The link lets you join it, then install the app.
- **[GitHub releases](https://github.com/clementine-player/Android-Remote/releases)**: the APK. It's the same app as F-Droid's, but F-Droid signs its builds with its own key, so one can't update the other: uninstall it to switch.

## 3. Connect

When it opens, the app looks for Clementine on your network and lists what it finds under **On your network**: tap your computer to connect. Your phone needs to be on the same Wi-Fi as the computer.

If your Clementine isn't listed, enter its address under **Or enter its address** and tap **Connect**. Discovery doesn't cross VPNs or separate networks (a guest Wi-Fi, say), but connecting by address often does.

If Clementine asks for an authentication code, the app asks you for it.

The first time, Android asks for the app's permissions. The app explains each one first:

- **Nearby devices** (Android 17 and later): needed to find and talk to Clementine on your network. Without it the app can't connect at all. If you refused it, the app offers **Open settings**, where you can allow it.
- **Notifications**: the player's controls, and your downloads' progress.
- **Phone**: to lower Clementine's volume during calls. You can refuse it.
- **Storage** (Android 9 and older): to save the songs you download.

Once you've connected, the app connects to that Clementine again by itself whenever it starts (*Settings → Connection → Auto-Connect*).

## 4. What it can do

- **Queue**: Clementine's playlists. Tap a song to play it.
- **Library**: your library by artist and album.
- **Internet**: Clementine's internet services, such as radio streams, when your Clementine offers them.
- **Search**: your library and Clementine's internet services.
- **Downloads**: the songs you've downloaded, and suggestions for what to download next.

Tap the mini player to open the player: seek, change the volume, love the song on Last.fm, read the lyrics and details, or download the song. The player's controls are also in the notification, on the lockscreen, and on Bluetooth headsets and watches.

**Downloading.** Download a song from the player, an album from the library, or a playlist from its menu. Clementine must allow downloads (step 1). Songs go to your phone's Music folder. To download only on Wi-Fi, turn on *Settings → Downloads → WiFi only*.

**Playing on your phone.** The **Play on** button switches between your computer and your phone. On the phone, Clementine keeps the playlist and streams the music to it. Clementine must allow playing on remote devices (step 1), and the app's *Settings → Advanced → Let Clementine play on this phone* must be on (it is unless you turn it off).

**Calls.** When you get or make a call, the app lowers Clementine's volume, and puts it back afterwards (*Settings → Player → Lower volume*).

**Tasker.** The app is a Tasker (and Locale) plugin: connect, disconnect, play, pause, play/pause, stop and next song.

Something not working? See [Troubleshooting](Troubleshooting).
