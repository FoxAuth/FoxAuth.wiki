## FAQs

1. Why this is Firefox only?

    Because the technique we used to detect TOTP input field and to accomplish autofil is **ONLY** available on Firefox. In other words, you can only manually fill it yourself on chromium-based browsers, via context menu or copying and pasting.  

    Even if you are to fill the codes via context menu, there is a chance that the input field is created by JavaScript method so extensions can't access it in the way we implement our feature on chromium-based browsers.  

    Check [this MDN article](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Sharing_objects_with_page_scripts) if you have any interest about that.

1. Why this extension doesn't work on some sites?

    If you mean Firefox account login page, please visit `about:config`, find `extensions.webextensions.restrictedDomains`, remove three values, `accounts.firefox.com`, `addons.cdn.mozilla.net`, `addons.mozilla.org` from it.
    
    If any other pages where **autofill doesn't work**, take Twitter as an example.
    1. check you **Container environment**. Foxauth will record and match it autoly. Or you may edit that entry by clicking its website icon.
    1. check your **username used to login**. Twitter uses username as `account name` in its TOTP. If you input your email address during login, Foxauth will match nothing. Instead, you can try username with the @ sign. But pls also note that this is case-insensitive.
        - Do note that this step is **NOT** required if you separate all your multiple accounts with Container already.
        - if you mean **Epic Games**, **Godaddy**, **Facebook** or any site uses **SSPanel**, please **DO** separate different accounts with Container. There is **nothing** I can do to accomplish autofill on those sites if you have multiple accounts under the same container.
        - if you mean any site as a custom instance of **Mastodon**, it is expected to be not working
    1. check issuer string saved in entries. If you are not confidence enough, you are **NOT** supposed to touch this. Or the autofill will most probably broken.

    If any page where you can't scan a QR, please try to:
      - right click **right on image**, if still can't work, you may,
      - magnify webpage and retry
    

1. Why some TOTP entries share the same icon but others don't / why some entry icons look different from website favicon?

    Those entry icons are set as the fallback one because there isn't any built-in one that can pair. Please [tell us](https://github.com/FoxAuth/FoxAuth/issues/new?template=logo_request.md) so that we can follow up.