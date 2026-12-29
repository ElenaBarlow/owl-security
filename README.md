# Owl Security: password reset email

A transactional password reset email, written by hand in HTML with no framework and no build step.

Table layout with inline styles, conditional comments for Outlook, a hidden preheader that shows in the inbox list instead of the first line of body copy, and one 600px breakpoint that takes the card full width on a phone.

The link carries a sample token rather than a live one, and the copy states the 30-minute expiry, because those are the two things that go wrong in a real reset.

`index.txt` is the plain-text version that ships alongside it.

**Live:** https://owl-security.pages.dev

## Viewing it locally

There is no build step. Serve the folder:

```bash
npx serve .
```

Or open `index.html` directly in a browser.
