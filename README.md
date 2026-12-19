# the5vs-tlc

A working reception assistant for an English academy, shown as a WhatsApp-style demo. One page, no build step.

Live: https://mohamed-oda245.github.io/the5vs-tlc/

## What it does

A customer writes in Arabic. The assistant answers what an academy's reception answers all day, books the free placement test, and hands anything it should not answer to a person. The booking appears on the academy's reception screen at the same moment it is made, so the demo shows both sides of one conversation.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The demo: customer phone view and reception desk view |
| `app.js` | Browser port of `api/desk.js`, the same actions and the same replies, with state kept in this browser |
| `engine.js` | The desk engine the two views run on |
| `fonts.css` | Arabic web fonts, self-hosted so the page has no external font calls |

## State

The demo keeps its state in this browser only, under the `localStorage` key `deskState.tlc.v1`. That is deliberate: a prospect who refreshes the page in the middle of a demo should not lose the booking they just made.

## What this does not do

- No WhatsApp account is connected. The conversation is simulated in the page.
- No message leaves the browser and no booking is stored on a server.
- The academy, its prices and its times are demo data.
- It is not the production desk. The production build is a separate service with a real number and a real database.
