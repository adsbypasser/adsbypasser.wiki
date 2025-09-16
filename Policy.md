# Policy

As the script grows, we need some criteria to define what to do or not to do.

I will write some explanation here so anyone can discuss about this if he/she needs some changes.

## What kind of sites can be added

So far we have four kind of sites:

1. image hosting sites
2. short-link sites
3. file hosting sites
4. text paste sites

Ads on them should be annoying enough. By annoying I mean:

- requiring you to wait before it can continue
- popping windows
- overlapping some shit above the real content

I'm not an anti-ad crusader, also I'm not a 24/7 programmer. So if I think some sites are not that annoying, I will reject those requests.

Also the site should be a general purpose site, i.e. it is designed to proxy a link or host a image. So a random news site or forum are not covered in this case.

**Note:** As per [#878](https://github.com/adsbypasser/adsbypasser/issues/878), I will not write code for file hosting or text paste sites. Please send a pull request if you want to add support for these.

## What should a handler script do

The script should:

- Remove/skip all continue pages or overlay elements if needed and possible.
- If the target is single (e.g. just one image or link), directly open the target.
- If there are multiple targets (e.g. it's an album or mirror links), leave the page as is.

The script must not:

1. Send user information to 3rd-party server without user's acknowledgment.
2. Break irrelevant sites (e.g. news sites, forums).
3. Be obfuscated or minified.
4. Contain unnecessary code or bloat.
5. Be difficult to maintain or extend.

## How to contribute

1. Fork the repository.
2. Create a new handler script in the `src` directory.
3. Test the script thoroughly.
4. Submit a pull request with a clear description of the changes.