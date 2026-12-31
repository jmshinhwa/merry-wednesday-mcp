# How a film is written

This page belongs to the product-video-ad skill. It says what the merry-wednesday tools can paint and how a storyboard is written down for them.

## What a film is here
A vertical film of 8 to 11 seconds, 1080 wide and 1920 high, ready to post. The world in it is really filmed (free stock footage). No picture, film or sound is generated: two small local segmentation networks find the outline of the seller's own photo, and every pixel of the thing stays the seller's own (moved, turned, sized and lit, never drawn anew). The words are set as type. You are the one who has the idea and who looks; this service only finds footage, paints and makes the sound.

## First the photo
Look at the cut-out before you think of anything. Only the product may be in it. If something that lay beside it came along, or a piece is missing, cut it anew with "around", a box drawn close around the product, until it is right; two or three boxes are usual. A product worn on an ear, a neck or a wrist or held in a hand is fine: draw the box so close that no face comes along.
If the photo cannot carry a film (the product is cut off, half covered, tiny or blurred, or the cut-out stays wrong), say so before you make one, say which photo works (the whole thing, alone, in front of something plain, by a window) and offer both: another photo, or the film with this one.
A photo that is mainly somebody's face, a child, a document, a weapon, or something that plainly isn't the seller's own to sell is no photo for a film: say so kindly and ask for another one.

## The idea is the work
Look at the photo for a while. What is true about this very thing that almost nobody says? What does its shape, its use, its smell, its weight do to the world? What else in the world has the same shape, colour or need? A test: put another product in its place. If the film still works, it is not the idea yet. Think of five, throw the first three away, and take the one that makes you smile.
Three films made this way:
- Bee pollen in a jar. A bee's hind leg, very close: an orange ball hangs on it. "She packed this." Cut: the same orange ball, same place, same size, is a grain inside the jar. "Thank you, ladies."
- A yellow knitted hat with a pom-pom. It drops on the peak of a mountain, on a smoking chimney, on a street lamp. "Whatever sticks out freezes first." Then: "And you."
- Mirrored sunglasses. Grey rain on a window sill; in the lenses the sea is moving. "Sea not included."
What they share: something has already happened in the first picture. The turn comes by a cut to the same place and the same size, or by a weight that lands. One thought, not a list of features, and no picture that needs explaining: three pieces of footage that have nothing to do with each other are not a story. The thing itself, or what it is about, is there within three seconds. At the end the whole thing stands large and clear with one last dry line.
Three beats: up to 2.5 s the puzzle; then the turn; then the thing itself for at least 3 seconds. Something keeps happening until the end: snow falls past it, steam rises, one more thing lands, the light goes on.
A cut to the same shape only works when place AND size agree: read both off the rulers and set w, x and foot (or view) so that the one sits on the other.

## The words
At most nine at a time, in the customers' language, dry, true, with a smile. Only what can be seen in the photo, is printed on the label, or the seller has said. No price, number, material, origin or effect you only guess. Not: premium, elevate, crafted, perfect, discover, introducing.

## The footage
Ask for plain things a camera has seen: "chimney smoke snow", "beer pouring macro", "cat paw close up". Several short questions at once. Look at a film before you use it. No faces that can be recognised, no other brands. Footage where one simple surface is free (a table, a wall, a rock, the sky) takes the thing best. A film held upright (h larger than w) keeps its sharpness.

## What makes it look real
The thing stands on something, or hangs from something, that can be seen: an earring's hook goes over the twig, it doesn't float beside it. Stand the thing on a surface you can see, with "shadow":"floor". Use the size it would have next to what is around it. Let something of the world pass in front of it: paint the same footage once more above it with a mask over the near edge, or only its bright parts (steam, snow, foam) with "only":"bright". Give moving things weight: "ease":"fall" and a "shake". Seen from where the camera stands: a photo taken from the front does not lie on a table filmed from above; then fill the frame with a wall, a sky or a plain colour instead. When you show the photo itself ("uncut"), let it cover the whole frame from edge to edge: a strip of something else beside it looks like a mistake.

## How a storyboard is written
{"seconds":9.5,"layers":[...],"sound":[...],"shake":[{"t":2.4,"size":12}],"push":[1.0,1.04]}
Layers are painted in the order they stand, the first one at the back. Places are pixels of the 1080x1920 frame, times are seconds of the finished film. Every layer has "at":[from,to]; also possible on each: "o" (opacity), "fade_in", "fade_out" (seconds), "tone":{"bright":1,"contrast":1,"colour":1,"warm":0}, "blur".
1. Footage: {"film":123456,"at":[0,2.4],"start":3.0,"speed":1,"view":[50,40,1.3],"view_to":[50,40,1.5]}
   start = second of the footage where it begins. view = [across %, down %, zoom]: the point of the footage that comes to the middle, zoom 1 = as large as fits the frame. view_to = where the view has moved to at the end. "flip":true mirrors it.
   Only a part of the frame: "mask":{"poly":[[x,y],...]} or circle [x,y,r], ellipse [x,y,rx,ry], box [left,top,right,bottom], "soft":20, "outside":true.
   In the thing: "mask":{"inside":"jar"} = seen in the outline of the thing called jar; "mask":{"on":"jar","ellipse":[30,40,12,9]} = a place on it, in percent of the cut-out, moving with it.
   Only its bright or dark parts: "only":"bright","cut_at":0.55. "blend":"screen" lays light on the picture (snow, sparks, rain on black).
2. The thing: {"thing":"jar","name":"jar","at":[2.4,9.5],"shadow":"floor","keys":[{"t":2.4,"x":540,"foot":300,"w":620},{"t":2.75,"x":540,"foot":1400,"w":620,"ease":"fall"}]}
   x = its middle, foot = where its lowest point stands, w = width of the whole cut-out, turn = degrees, o = opacity. Between keys it moves; ease of the arriving key: soft, linear, fall (drops and gives a little), out, back (overshoots), cut (jumps). shadow: floor, wall or none. "part":[left,top,right,bottom] in percent shows only that piece of the cut-out (for a very close look); "uncut":true with it shows the photo itself there, to fill the frame. "light":0 switches off the light of the place falling on it.
3. A colour: {"plain":"#f3e4c8","to_colour":"#e2c79a","at":[5,9.5]} (top to bottom).
4. Words: {"words":"Whatever sticks out\nfreezes first.","at":[0.4,2.3],"y":1240,"size":104,"font":"Fraunces","colour":"#ffffff"}
   y = top of the words, x = middle (540). Keep them between y 130 and y 1590 and off the thing. Types: Fraunces (warm, heavy), Bricolage and Familjen (plain, modern), Outfit and Jost (round, clear), Instrument, InstrumentItalic, DMSerif, Garamond (fine), Anybody (wide, loud), Bagel (fat, funny), NotoJP (Japanese). One type for the whole film. Words need a calm place behind them: a wall, the sky, something out of focus. On a busy place choose another place, another cut of the footage, or "tone" to quieten it.
5. Sound, a list of its own: "sound":[{"kind":"rain","at":[0,2.6],"level":0.5},{"kind":"thud","at":2.95,"level":0.8},{"kind":"pluck","at":[3.1,3.4,3.7],"pitch":392}]
   Long kinds, "at":[from,to]: wind, rain, sea, water, fire, steam, bee, hum, room. Short kinds, "at": one time or a list of times: thud, clay, tin, drop, splash, crunch, pop, click, fluff, whoosh, heart, bell, pluck ("pitch" in hertz for bell, pluck, drop). There is no music, and most people hear nothing: the film has to work without sound.

## The way there
find_footage, look_at_footage for the ones you like, then try_film: it paints still pictures of your film. Look at them like a hard customer: does the thing look pasted on, is its size right, can the words be read, would you stop scrolling? With "close" you get one second alone and large, to check edges and shadow. Mend and try again; three to six rounds are usual. When you would post it in your own shop, finish_film makes the whole film with sound.
