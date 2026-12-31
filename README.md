<img src="app/icon.png" width="96" alt="">

# Figma (for astraOS)

Figma on [astraOS](https://github.com/tnuproject/astraos): the official site, www.figma.com/files, in a window of its
own, with **Bubble Motion**, the springs of astraOS.

> **Not affiliated with Figma, Inc.** This is an unofficial app. Figma, Inc. neither made, approves nor
> supports it. Figma and its logo are trademarks of Figma, Inc; they are used here only to say which service the app shows.

## What it does

- It opens www.figma.com/files in a window that looks and moves like the others of astraOS. What is pressed gives way
  and bounces back, and menus and dialogs grow out like bubbles. With reduced motion all of that is off.
- Sign-in, cookies and history are in the folder of this app, apart from the browser.
- The address is always to be seen, so that nobody has to guess where a password goes.
- Several files stand beside each other as tabs.
- Fonts installed on the computer reach Figma only through a helper that Figma makes for macOS and Windows; the fonts of Google and of the team work.

The editor of Figma is a web app on every system: that is why this app shows the official site.

It adds no blocker, takes no advertising away, downloads nothing and gets around no protection: what one
sees is the site as Figma serves it, under its terms.

## What it is made with

- **[Firefox](https://www.mozilla.org/firefox/)** by Mozilla (Mozilla Public License 2.0) shows the site. It
  is the one that astraOS brings along; it is not changed and not part of this package. `app/bin/web` starts
  it with settings and a profile of its own. Firefox is a trademark of the Mozilla Foundation.
- `app/bin/dress.cfg`, `window.css`, `page.css` and `DressChild.sys.mjs` are the window and the springs.
- `app/src` is the part in Lyra, which starts it all and has the page "App Info".

## On phones

On a phone with astraOS it shows the official site, dressed for a phone: a bar of its own below, back by the edge, downloads and
sharing with those of the system, and sign-in and history apart from the browser. The common half of such apps is
[mobile/clients/site](https://github.com/tnuproject/astraos/tree/mobile/mobile/clients/site) of astraOS; what is special to
this one is `app/phone/src/site.lyra`. Figma itself lets phones look at files
and comment on them; drawing needs a computer.

## Building

    bash pack.sh OUT.apkg KEY

makes the package with the tool `apkg` of astraOS. There is nothing to compile.

## Licence

GNU GPL, version 3 or later. The icon belongs to Figma, Inc. and is not covered by it.
