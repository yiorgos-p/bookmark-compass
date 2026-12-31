---
title: Bookmark Compass
---

# Bookmark Compass

A browser extension for anyone whose bookmarks have piled up over the years: the companion to
[Tab Compass](https://yiorgos-p.github.io/tab-compass/). It finds pages saved more than once, dead links, bookmarks
you never open and messy folders, and sorts loose bookmarks into folders by topic. Nothing changes until you choose,
and every change can be undone for 30 days. It all runs in your browser.

## Get it

- **Firefox**: [addons.mozilla.org](https://addons.mozilla.org/firefox/addon/bookmark-compass/)
- **Chrome**: on the Chrome Web Store soon (it installs in Microsoft Edge from there too)

## Privacy

Bookmark Compass has no servers, no accounts, no analytics and no ads, and its developer never receives any of your
data. Only **Check links** goes online, and only to the sites of your own bookmarks. Read the
[privacy policy](privacy/).

## Questions

**Why does my Firefox history start only a few years back?** Firefox keeps about 100,000 pages of history and drops
older visits to make room, even visits to bookmarked pages. Nothing was cleared: that's as far back as yours reaches,
so "Not opened" can only tell that far back. To keep more from now on, open `about:config`, add
`places.history.expiration.max_pages` as a Number, and set it to a bigger number, like 250000. The history file
grows with it (about 200 MB at 250,000 pages). Visits Firefox already dropped don't come back, and an extension
can't change this setting for you.

**And in Chrome?** Chrome notes when you open a bookmark from your bookmarks (since Chrome 114, May 2023), so "Not
opened" goes back to then. A bookmark you opened by typing its address may still count as not opened.

**Can I undo a change?** Yes, for 30 days, from the Undo button at the top. Before the first change of each day,
Bookmark Compass also saves a snapshot of all your bookmarks.

## Help and feedback

Something not working, or an idea? [Open an issue](https://github.com/yiorgos-p/bookmark-compass/issues/new/choose).
