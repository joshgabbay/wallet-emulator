# Wallet Emulator

A single web page that recreates the look and feel of a ticket in a phone wallet: swipeable cards, a built-in editor, and
a full-screen mode when it's saved to an iPhone home screen. I built it as a learning project, to see how close plain
HTML, CSS and JavaScript could get to a native iOS app.

> [!IMPORTANT]
> **These are not real tickets.** The cards are pictures made of HTML. They have no barcode, no NFC and no link to any
> ticketing system, so they can't be scanned and won't get anyone into anything. Don't use this to enter an event, or to
> sell, send or show someone a ticket as if it were real. That can be fraud.
>
> This project isn't affiliated with, or endorsed by, Apple, Ticketmaster, or any artist or venue. Their names and logos
> belong to them.

## See it in action

<p align="center"><img src="docs/demo.gif" width="300" alt="Swiping between three sample cards, then opening the editor, changing the event name and saving it"></p>

| Cards | Editor | After saving |
|---|---|---|
| <img src="docs/cards.png" width="250" alt="A sample card with a large SAMPLE mark across it"> | <img src="docs/editor.png" width="250" alt="The editor, with a field for each detail on the card"> | <img src="docs/edited.png" width="250" alt="The same sample card showing the new event name"> |

The recording and screenshots use made-up events. For these pictures, the cards' branding was swapped for plain colors and
a SAMPLE mark was added, so they look different from the cards in the code. The layout, swiping and editor are the real app.

## What it does

- **Swipeable cards.** One card per screen, with dots that follow your position.
- **Editing in place.** The card details can be changed inside the page, and the cards redraw on save.
- **Remembers changes.** Edits are kept on the device. Nothing is sent to a server, and there are no accounts.
- **Looks like an app.** Opened from the home screen, it fills the display and respects the notch.

## How it's built

There is no framework, no build step and no dependencies. Everything is in `index.html`, with the images included inside it.

| Part | How it works |
|---|---|
| Swiping | Native CSS scroll snapping, so the phone handles the motion. An earlier version tracked touches in JavaScript. |
| Position dots | A scroll listener works out which card is in view. |
| Data | An array of objects saved as JSON in `localStorage`, with built-in defaults if nothing is saved. |
| Drawing | Each card is built from its object, so the editor and the cards always share the same data. |
| Full screen | Apple's web app meta tags, plus safe-area spacing for the notch. |

## The interesting problem: edits that disappeared

The editor used to be its own page. Edits made there in Safari saved correctly, but never showed up in the version on the
home screen.

The cause is that iOS gives each home screen web app **its own separate storage**. Safari and the home screen app were
reading two different copies of `localStorage`, even though they had the same address.

The fix was to put the editor and the cards in one page, so both always use the same storage. The old editor address,
`edit.html`, now just forwards to it.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: cards, editor and images |
| `edit.html` | Forwards the old editor address to the app |
| `icon.png`, `icon_flat.png` | Home screen icons |
| `CONTEXT.md` | Developer notes |
| `docs/` | The pictures in this README |

## Status

Finished as an experiment in 2026, and not maintained.
