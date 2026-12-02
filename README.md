# morning-coffee-releases
Installers and update feed for Morning Coffee. Releases only; the code lives elsewhere.

## Installing

Morning Coffee is a local desktop app that builds a daily personal newspaper. The builds are not
code-signed, so Windows and macOS warn about them. The steps below are needed for the first install
only. After that, Morning Coffee offers each new version itself at launch, and it installs the
update only when you click.

Download the latest release from
https://github.com/bpjohnson/morning-coffee-releases/releases/latest. Under Assets, take the
`_x64-setup.exe` for Windows or the `_universal.dmg` for macOS. You can ignore the other files
there.

### Windows

1. Download the `.exe`. Edge may warn about it, because few people have downloaded it
   yet. That warning is expected here. To keep the file, open the `…` menu on
   the download, click **Keep**, then **Show more**, then **Keep anyway**. If the browser instead
   says the file is malicious or unsafe, don't keep it.
2. Run the `.exe`. A blue "Windows protected your PC" box may appear with only a **Don't run**
   button. Click **More info**, then click **Run anyway**.
3. The installer then runs as usual. Follow its steps, then open Morning Coffee from the Start menu.

If Windows 11 says Smart App Control blocked the app, there is no **Run anyway**. Smart App Control
can block unsigned apps, and it has no way to allow a single app. The only way past it is to turn
Smart App Control off in Windows Security → App & browser control → Smart App Control settings.
That turns it off for the whole PC, so do it only if you are comfortable running without it. On a
work or school PC, your organization may block these steps.

### macOS

1. Open the `.dmg` and drag Morning Coffee to Applications.
2. Open it once. macOS says it can't verify the app; click **Done** (not **Move to Trash**).
3. Open System Settings → Privacy & Security, scroll down to Security, and next to "Morning Coffee
   was blocked…" click **Open Anyway**. The button shows for about an hour after you try to open
   the app. Confirm with your password or Touch ID, then click **Open**.
4. If macOS instead says the app "is damaged and can't be opened" and offers no Open Anyway,
   download the `.dmg` again from this page and repeat steps 1 and 2. If the fresh copy says the
   same, run this in Terminal and open it again:

```bash
xattr -cr "/Applications/Morning Coffee.app"
```

It strips every extended attribute from the app, the quarantine flag among them, so run it only on
a copy you downloaded from this releases page. It can't fix a download that really is broken: if
the app still won't open, download the `.dmg` again.
