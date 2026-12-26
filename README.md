<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="295" alt="notes">
  </picture>
</h1>

<p align="center"><b>Write it down before you forget it.</b><br>A simple notes app that works without internet.</p>

<p align="center">
  <img src="preview.png" width="560" alt="Notes in dark mode, with four notes: Ideas, Trip to Minca, Groceries and Books to read.">
</p>


Notes opens fast and stays out of your way. Give a note a title, write, and it's saved as you type.

**[Open Notes](https://notes-mui.netlify.app)**. No account, no sign-up.

## What you can do

- Write, edit and delete notes.
- Search everything you've written.
- Sort by name, or by when you created or changed them.
- Share a note with another app.
- Pick your own two colours, a text size, and light or dark.

## Get Notes

1. Open [notes-mui.netlify.app](https://notes-mui.netlify.app) on your phone or computer.
2. To keep it as an app, choose **Install** or **Add to Home Screen** in your browser's menu.

After the first time, it opens without internet.

## How to use it

1. **Press the pencil** and give your note a title, up to 30 letters.
2. **Write.** There's no save button, because you don't need one.
3. **Tap a note to select it,** and tap twice to open it.

With a keyboard:

| Press | To |
|---|---|
| Ctrl + D | Create a note |
| Ctrl + Enter | Open the note you're on |
| Ctrl + A | Select all, once you've selected one |
| Ctrl + Delete | Delete the selected ones |
| Ctrl + L | Switch between light and dark |

## Is it safe?

- Your notes stay in your browser. Nobody else can read them, and nothing is sent anywhere.
- That also means there's no copy. If you clear your browser's data, they're gone.
- They aren't locked. Anyone who uses your browser can open them.

## Questions

**Can I see my notes on another device?** No. Each browser has its own.

**Why can't I find a note I know is there?** Type your search in lowercase. It doesn't find capital letters yet.

**How do I delete everything?** **Settings → Delete app data**. You can't undo it.

**Can I run it on my computer?** Yes. Download the project, open a Terminal in its folder, run `python3 -m http.server`, and open
[localhost:8000](http://localhost:8000).

## Want to help?

It's plain HTML, CSS and JavaScript, with nothing to install. [Open an issue](https://github.com/dejesusbg/notes/issues) if something breaks.

The look comes from [md3](https://github.com/dejesusbg/md3) · [MIT license](LICENSE)
