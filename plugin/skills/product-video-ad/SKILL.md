---
name: product-video-ad
description: Make a finished vertical video ad (Reel, TikTok, Short, story) out of one photo of a real product. For people who sell something and say things like "make a video ad for my product", "turn this photo into a reel", "I need something to post this week", or "I have no idea what to film".
---

# One photo, one finished ad

The person sells something, often made by hand, and has no film of it. You have the idea and you look at the pictures. The merry-wednesday tools cut the product out of the photo, find filmed footage, paint the film and add the sound. No picture, film or sound is generated, so the product stays exactly what is in the photo.

## The photo
- A web address of the photo or of the product's page in a shop: give it to `open_product`.
- A photo that sits on a phone or computer, or was attached to this chat: a tool like this can't receive it from the chat. Call `open_product` without an address, hand the person the page it returns, and go on when they say it is there.
- Look at the cut-out before anything else. Something came along that isn't the product, or a piece is missing: cut again with `around`.

## The idea
How a film is written, and what the tools can paint, stands in [film-guide.md](film-guide.md) beside this page. Read it before you think of an idea. Three things decide whether anybody stops scrolling:
- **It fits only this product.** Put another product in its place. If the film still works, look further.
- **Read the label, the shape, the wear, the date.** The best lines come from something true that stands in the photo and that nobody has said.
- **Write in the language the customers buy in**, the way a dry, friendly person of that country would say it. Never translate a joke. Make a new one.

Don't ask the person a list of questions. If one fact would make the film better and the photo can't tell it, ask for that one fact while you show the first stills.

## The stills
Use `try_film` until you would post it in your own shop. Be a hard customer: does the product stand on something, is its size right beside the things around it, can every word be read on a phone? Say in one line what the film does, then show or describe the stills. If the person asked for the finished film, go on and make it. If they only wanted to see an idea, ask first.

## The finished film
`finish_film` takes one to a few minutes. When it answers that it is still painting, call it again with only the `product_id`.

Then give the person, short and in their language:
1. The address of the film's page. It is there for 30 days and can be deleted there at any time.
2. What was changed on the product and which scenes are other people's footage, in one plain sentence. If a viewer could take a bottle, a hand or a place in the footage for theirs, say so.
3. A caption to post with it: two or three lines in the voice of the shop, no string of hashtags, nothing the photo or the person hasn't said.
4. If the joke hangs on a day or a season, until when it works.

You saw still pictures and can't hear: ask them to play it once with sound.

## What is never written into a film
No price, material, origin, effect, review or number that the photo, the label or the person hasn't given. No recognisable faces, no other maker's brand.

## When it doesn't go
- Too few pixels, or the product is half hidden: ask for one photo of the whole product in front of something plain, and say why.
- The day's free films are used up: the answer says when it goes on. Pass that on, and keep the storyboard so that nothing has to be thought of twice.
