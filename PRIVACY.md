# Privacy policy

For Sonarune, the desktop music client for Jellyfin from
<https://github.com/Ariazonaa/sonarune>. Last changed: 13 December 2026.

Sonarune is an independent project. It is not affiliated with Jellyfin or
ListenBrainz.

## In short

- The maintainer collects nothing. Sonarune has no server and no account of
  its own, and sends no statistics and no crash reports.
- It talks to the Jellyfin server you sign in to. Whoever runs that server
  sees what you do there, as with any Jellyfin client.
- What you listen to goes to ListenBrainz only if you enter a token for it.
- The play history and recent searches are kept on your computer until you
  delete them.

## Signing in, and where credentials are kept

Your user name and password go to the Jellyfin server whose address you
entered, and nowhere else. With Quick Connect no password is typed or stored.

The server answers with an access token. Sonarune keeps the token and, after a
sign-in with a password, the password too, so that it can renew a sign-in that
has run out. Both are in the Windows Credential Manager, or on Linux in the
desktop's keyring (GNOME Keyring, KWallet). On a Linux desktop without a
keyring they are held in memory only, until the app quits. The ListenBrainz
token is kept the same way. None of them is written to Sonarune's database, to
an export or to a log.

If the server's address starts with `http://`, the connection is not
encrypted, and others on the network can read what is sent, the password
included. Use `https://` outside your own network.

## What Sonarune sends

| Contacts | Sends | When |
| --- | --- | --- |
| your Jellyfin server | your sign-in; the app's name and version, "Windows" or "Linux" as the device name, and a random id made for this installation | with the sign-in and the requests after it |
| your Jellyfin server | what you search for and open, and your changes to favorites, playlists and tags | as you do it |
| your Jellyfin server | which track plays, the position, whether it is paused, and when it stops | during playback |
| your Jellyfin server | requests to download each track of the library once | only with "Analyse the library in the background" on (off by default); the analysis itself runs on your computer |
| `api.listenbrainz.org` | your ListenBrainz token; artist, title and album of the playing track, and the time you began listening once it counts as a listen (half the track or four minutes) | only while a ListenBrainz token is saved (none by default) |
| `github.com` | the version of the updater component, nothing about you | once per start, to look for updates; "Check for updates automatically" in Settings switches it off. Also when you look for or install an update yourself |
| `s3-us-east-2.amazonaws.com` | which visualizer preset is wanted | only with "Online presets (Butterchurn Weekly)" on (off by default) |

Every server you contact sees your IP address. GitHub serves its downloads
from further addresses of its own.

What these services keep is up to them: for your Jellyfin server ask whoever
runs it; for the others see the privacy policies of
[ListenBrainz](https://metabrainz.org/privacy) (MetaBrainz),
[GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
and [Amazon Web Services](https://aws.amazon.com/privacy/). A Jellyfin server
can also have plugins that pass on what you play; Sonarune has no part in that.

The window is drawn by Microsoft's WebView2 on Windows, for which
[Microsoft's privacy statement](https://privacy.microsoft.com/privacystatement)
applies, and by WebKitGTK on Linux. It shows only the app's own pages.

Title, artist, album and cover of the playing track are handed to the media
controls of your system, which show them to anyone who can see your screen.

## What is kept on your computer, and for how long

On Windows in `%APPDATA%\io.sonarune.app`, on Linux in
`~/.local/share/io.sonarune.app`, in the database `sonarune.db`:

| What | Holds | Kept |
| --- | --- | --- |
| play history | for every track you listened to: title, artist, album, length, when, for how long, and on which server and account | until you delete it; there is no time limit |
| queue | the tracks in it and the position | until it is replaced or you sign out |
| server and account | address and id of the servers you used, when they were first and last reached, your user name, confirmed certificates, the random id of this installation | until you delete the folder; certificates until you forget them in Settings |
| sound analyses | how a track sounds (tempo, key, timbre), by the track's id; made for tracks you play and for the library if you switch that on | until 30 days after a complete analysis run no longer finds the track on the server, otherwise until you delete the folder |
| settings | your settings, including the names of output devices with a sound profile | until you change them or delete the folder |

A damaged database is renamed to `sonarune.db.broken-…` and stays in that
folder until you delete it.

In the app's browser storage, on Windows in
`%LOCALAPPDATA%\io.sonarune.app`, on Linux in the folder above:

| What | Holds | Kept |
| --- | --- | --- |
| recent searches | your last eight search terms, per account | until newer ones replace them or you clear them |
| view settings | layout, theme, smart views, equalizer presets, lyrics timing corrections, visualizer favorites | until you change them or delete the folder |

Covers are cached in `%LOCALAPPDATA%\io.sonarune.app\covers`, on Linux in
`~/.cache/io.sonarune.app/covers`, up to a size limit you can set (256 MB by
default); the oldest go first.

Tracks you download and files you export are saved in your Downloads folder
and stay there until you delete them.

The log is kept in memory only and is gone when the app quits. "Export
diagnostics" writes it to a file on your computer, with addresses,
credentials, ids and paths taken out. Sonarune does not send that file
anywhere.

## Your controls

- **Play history:** switch off "Record history" in Settings to stop recording.
  On the History page, remove single plays or use "Clear history" to delete
  all plays of your account. Plays recorded under another server's id are
  listed in Settings → Play history and can be deleted there.
- **Recent searches:** "Clear" on the Search page.
- **ListenBrainz:** "Remove" next to the token in Settings ends the
  submissions and deletes the token. What was already submitted has to be
  deleted at ListenBrainz.
- **Updates, sound analysis, online presets:** each has its own switch, named
  in the table above.
- **Covers:** "Clear cache" in Settings.
- **Signing out** ends the session on the server if it can be reached, and
  deletes the token, the password, the ListenBrainz token and the queue from
  your computer. The play history, recent searches, settings, the server's
  address and your user name stay.

Playback reports to the Jellyfin server cannot be switched off in Sonarune.
What the server recorded has to be deleted there.

## Deleting everything

On Windows, uninstall Sonarune under Settings → Apps and tick "Delete the
application data". That removes both folders above and the saved credentials.

Without that tick, or when the uninstaller is run silently, your data stays in
place. To remove it by hand, sign out in the app, which deletes the
credentials, then uninstall and delete the two folders.

On Linux, sign out, remove the app, and delete
`~/.local/share/io.sonarune.app` and `~/.cache/io.sonarune.app`.

## Sharing

The maintainer receives no data from the app and so has none to share or sell.
Data reaches others only in the ways listed above.

If you open an issue on GitHub, what you write and attach there is public.
Look through a diagnostic file before you attach it.

## Changes and questions

Changes to this policy are made in this file, and its
[history](https://github.com/Ariazonaa/sonarune/commits/main/PRIVACY.md)
shows them. Questions are welcome as an
[issue](https://github.com/Ariazonaa/sonarune/issues), or by mail to
gh@ariazonaa.net if they should not be public.
