Welcome to the FoxAuth wiki!

## Privacy Policy

We don't have any server on our side. This extension never try to reveal, read or send away your password but detects password input field to:
  1. avoid injecting complete content scripts everywhere to improve performance.
  1. listen if TOTP input field occurs after password field.

It neither connects to any remote server unless it is about to sync secret tokens, at your consultant, via platform at your choice. They have their terms so check it if concerned.

## Other FAQs

1. Why this is Firefox only?

    Because the technique we used to detect TOTP input field and to accomplish autofil is only available on Firefox. In other words, you can only manually fill it yourself on chromium-based browsers, via addon context menu or copying and pasting. Check [this MDN article](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Sharing_objects_with_page_scripts) if you have any interest about that.

2. How can I donate?

    The owner has no will to accept any. Check other members if you hope to.