# What's new

Releases are listed newest first. Each platform has its own version tag
(`desktop-v…`, `android-v…`, `ios-v…`).

## Android 0.1.0, test build (5 December 2026)

The first Android build of Brain, for 64-bit phones on Android 7 or newer. It's a
pre-release: install it from the APK on the release page.

- **The whole app on your phone:** Library, Inbox, Collections, Capture, Notes,
  Archivist, Compare and Settings. It fits phones held upright or sideways, tablets
  and unfolded foldables.
- **Share a reel to Brain:** in Instagram, tap Share and pick Brain. Brain reads the
  public post and names the memory with a small model that runs on your phone.
  When it isn't sure, it asks you in the Inbox ("Save this as …?" or "What should
  I call this one?").
- **Years and seasons:** for films and shows, Brain looks up the year and number of
  seasons on Wikidata. Only the title is sent. You can turn this off in Settings.
- **Encrypted on your phone:** memories are stored in an encrypted database whose
  key stays in Android's keystore. No account, no analytics.

Known limits: Brain reads reels only while it is open; it doesn't yet read text
shown in the video or what is said in it; the reader model (about 1.1 GB) is not
included and is chosen in **Settings → Reader**; there is no sync between devices
yet; Instagram links are the only links Brain reads on the phone so far.

## Desktop 0.1.0 (7 October 2026)

The first desktop release of Brain, for Windows and macOS.

- **Save anything you want to remember:** text, links, screenshots and PDFs.
  Brain reads links and PDFs in the background and keeps the evidence it found.
- **Types and details:** choose a type (book, film, song, place, recipe and more)
  and fill in details that suit it, like singer and movie for a song, or
  destination type and trip style for a place. Add your own fields too.
- **Organize:** custom types up to three levels, tags, notes, an Inbox for
  memories that need a look, and a Bin you can restore from.
- **Find things again:** search your library or ask the Archivist, which only
  looks through what you saved.
- **Private by design:** everything stays on your computer. No account, no
  analytics.
- **Updates:** the Windows app checks for new versions on its own. On macOS,
  download new versions from the releases page for now.

Known limits: screenshots are kept but not read yet (no text recognition), and
the vault isn't encrypted yet. Windows may show a SmartScreen warning and macOS
asks you to choose **Open Anyway** on first launch, until the apps are signed.
