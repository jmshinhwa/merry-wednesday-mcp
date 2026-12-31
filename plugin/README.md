# Product Video Ads & Reels by Merry Wednesday

You have one photo of the thing you sell and nothing to post. Say so. A few minutes later there is a 10-second video ad with your own product in it, ready for Instagram Reels, TikTok or YouTube Shorts.

> "Can you make a reel for my mug? I have no idea what to film."

**Cherry season is over.** *(two cherries on a branch)* **Not these.** *(the two painted ones on the mug)* **Cherries, all winter.** *(the mug, snow falling past it)*

Claude has the idea, chooses the scenes and looks at stills of its own film until it would post it. The Merry Wednesday service cuts your product out of your photo, paints the film and adds the sound. What comes back: a vertical film, 8 to 11 seconds, 1080 x 1920, with sound, a caption to go with it, and a picture that marks every place where your product was touched.

## Say
- "Make a video ad out of this product photo:" and the address of the photo or of the page in your shop
- "Make a video ad out of my product photo." The photo is on your phone? Claude gives you a page where you drop it.
- "Same product, new idea, for next week."

No photo at hand? Try our hat: https://raw.githubusercontent.com/jmshinhwa/merry-wednesday-mcp/main/assets/hat_photo.jpg

Write in your own language. Films in English, German, Spanish, Portuguese and Japanese have come out of it so far.

## What it doesn't do
- It draws nothing. No picture, film or sound is generated. The scenes were filmed by people with cameras (Pexels), your product is your photo, the words are set as type. Two small segmentation networks, BiRefNet lite and ISNet, only find the outline of your product.
- No talking faces, no voice, no music. There are sounds: wind, rain, a thud, a bell.
- It doesn't post anywhere. You get the film.
- A dark or tiny photo makes a weak film. One product, whole, in front of something plain works best.

## If something doesn't work
- **"Too few pixels":** give the original photo, not a small preview.
- **The wrong thing was cut out:** say "only the mug, without the log". Claude draws a closer box.
- **The film takes longer than a few minutes:** say "is it ready?". The film's page fills up by itself, too.
- **Anything else:** support@jmshinhwa.org

## What it costs
Films made here are free within a daily limit: at most 3 for one product, and 40 a day for everybody together. No account, no card. When the day's films are used up, Claude tells you when it goes on. Who needs films every week can buy some at jmshinhwa.org/merry-wednesday and gets an address of their own for Claude with them.

## What is sent, where, and for how long
This plugin contains two skills written as text (with one page on how a film is written) and the address of one remote server, `https://mcp.getreadystack.com/adfilm/mcp`, run by Rulestamp. It contains no code and no hooks, and it reads none of your files.
- **Sent to that server:** the photo or shop address you give, or the photo you drop on its page; the short searches for footage; the storyboard of the film.
- **Sent on:** only the footage searches, to Pexels. Never your photo.
- **Where:** our own machines in the United States and South Korea.
- **How long:** a photo without a film is deleted within a day; a film and its photo after 30 days, or at once when you press Delete on the film's page.
- **Who you are:** not asked. To count films per day, the server keeps a code that changes every day instead of your internet address.

Privacy: https://jmshinhwa.org/privacy/ · Help: support@jmshinhwa.org · Made by Rulestamp. Not affiliated with Anthropic, Pexels, Instagram, TikTok or YouTube.
