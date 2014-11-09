As the script grows we need some criteria to define to do or not to do.

I will write some explanation here so anyone can discuss about this if he/she need some change.

## What kind of sites can be added

So far we have four kind of sites:

1. **image hosting sites**
2. **short-link sites**
3. **file hosting sites**
4. **paste bin sites**

And they should have ads on their pages that annoying enough. By annoying I mean, requiring you to wait or click continue, popping windows, overlaying some shit above the real content ... etc.

I'm not an anti-ad crusader, also I'm not a 24/7 programer. So if I think some sites is not that annoying to me, I might reject those requests. If you want that site badly, you could write the script and make a pull-request.

## What should a handler script do

The script must **not**:

1. Send user information to 3rd-party server without user's acknowledgment.
2. Break irrelevant sites.

The script should:

1. Remove/skip all continue pages or overlay elements if needed and possible.
2. If the target is single (e.g. just one image or link), directly open the target.
3. If there are multiple targets (e.g. it's an album or mirror links), leave the page as is.
