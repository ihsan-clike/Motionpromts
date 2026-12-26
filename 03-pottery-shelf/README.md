# Pottery shelf

[![Pottery shelf](preview.webp)](video.mp4)

[See it on X](https://x.com/ihsanmotion/status/2136734944479019256)

- `index.html`: the working page, open it in a browser
- `video.mp4`: the recording
- `prompt.md`: paste it into Claude to build your own

## Prompt

```
Build a one-file HTML hero for Fennick, a pottery shop. three.js from a CDN, no image files. Warm plaster wall (#f6ecdc to #c4b39c) with soft window light on it. On the wall, behind the pots, a huge "Take one down." in Young Serif, #2a1f18, 9.6vw wide type, centered near the top.

A long oak shelf crosses the screen at 63% height, camera straight on, fov 26. Seven lathe-turned pots with slightly wavy walls stand on it and fill the width: tall bottle, bowl, jug with handle, mug with handle, big round moon jar, small cup, bud vase.

Real glaze: MeshPhysicalMaterial, roughness .2, clearcoat 1, brown rim, tiny dark specks, bare clay foot with a wavy drip edge. Environment map: a dim warm room with one tall paned window, so every pot reflects that window. Sun from upper left, soft shadows on the wall.

Click a pot: it springs off the shelf to the center, twice as big, in front of the headline, turning slowly. Drag to spin it. The others slide aside. Click the wall or press Esc and it goes back. Hovered pots lift a little.

Bottom bar: name and price left, six round glaze dots center, Add to bag right. Cobalt #1b3f9f, celadon #6f9c86, persimmon #c94a14, oat #eadfc8, tenmoku #3b1a0e, marigold #e39a1c. Pick one and the new glaze pours down from the rim in 1.9 seconds.

The pour is the star, do it in the shader: a wavy front with 13 uneven drips running ahead, the longest a third of the pot, thick raised glossy edge, old color below until it's covered. The button takes the glaze color. Logo, small nav and a working Bag counter on top.
```
