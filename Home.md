Welcome to the FoxAuth wiki!

## Privacy Policy

TL;DR: We **NEVER** collect anything from you, **EVER**！！！

We don't have **ANY** server on our side. This extension **NEVER** try to reveal, read or send away your password but detects password input field to
  1. avoid injecting complete content scripts everywhere to improve performance.
  1. listen if TOTP input field occurs after password field.

It neither connects to any remote server unless it is about to sync secret tokens, at your consultant, via platform at your choice. They have their terms so check it if concerned.

In any case, your secret tokens will **NEVER** be revealed to any irrelevant third party under manipulation of FoxAuth.

## Other FAQs

1. Why this is Firefox only?

    Because the technique we used to detect TOTP input field and to accomplish autofil is **ONLY** available on Firefox. In other words, you can only manually fill it yourself on chromium-based browsers, via context menu or copying and pasting.  

    Even if you are to fill the codes via context menu, there is a chance that the input field is created by JavaScript method so extensions can't access it in the way we implement our feature on chromium-based browsers.  

    Check [this MDN article](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Sharing_objects_with_page_scripts) if you have any interest about that.

1. What about permissions?

    TL;DR: it will just do what is necessary. Nothing more but also nothing less.

    - `Access your data for all websites`: every site this add-on is to scan QR and fill OTP key requires the corresponding permission. I may keep listing, but this will ensure the maximum compatibility or there will be a new release for every new site with 2FA support.
    - `Input data to the clipboard`: for copying feature.
    - `Display notification to you`: let you know if accounts have been added, that's all.
    - `Access browser tabs`: for auto-fill feature this add-on need to know which tab is being operated & its current URL.
    - `Store unlimited amount of client-side data`: just in case you have a trunk of account. It just uses as much space as needed.

1. Why this extension doesn't work on some sites?

    If you mean Firefox account login page, please visit `about:config`, find `extensions.webextensions.restrictedDomains`, remove three values, `accounts.firefox.com`, `addons.cdn.mozilla.net`, `addons.mozilla.org` from it.
    
    If any other pages where **autofill doesn't work**, take Twitter as an example.
    1. check you **Container environment**. Foxauth will record and match it autoly. Or you may edit that entry by clicking its website icon.
    1. check your **username used to login**. Twitter uses username as `account name` in its TOTP. If you input your email address during login, Foxauth will match nothing. Instead, you can try username with the @ sign. But pls also note that this is case-insensitive.
      - if you mean **Epic Games**, please separate different accounts with Container. There is **nothing** I can do to accomplish autofill if you have multiple Epic Games accounts under the same container.
    1. check issuer string saved in entries. If you are not confidence enough, you are **NOT** supposed to touch this. Or the autofill will most probably broken.

    If any page where you can't scan a QR, please try to:
      - right click **right on image**, if still can't work, you may,
      - magnify webpage and retry

1. How can I donate?

    The owner has **no will** to accept any. Check other members if you hope to (if any member would like to accept donation, please add link as unordered link below):
      - [example member](example link)
    

1. Why some TOTP entries share the same icon but others don't / why some entry icons look different from website favicon?

    Those entry icons are set as the fallback one because there isn't any built-in one that can pair. Please [tell us](https://github.com/FoxAuth/FoxAuth/issues/new?template=logo_request.md) so that we can follow up.