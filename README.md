# 🌷 For Zenii · floating flower garden

A heart-shaped flower garden under a night sky, made in code.

The border is white flowers. The inside is every colour. Every flower blinks on and off like a fairy light.
Butterflies fly above the flowers. The camera spirals down from the sky with the moon behind it.
Then the flowers lift off the ground and float together into a photo.

This copy is a gift for **Zenii**.

## See it

Open the live page: https://sushantakonwar3-svg.github.io/for-zenii-flower-garden/

## Run it

You need **Node.js** (https://nodejs.org).

```shell
cd for-zenii-flower-garden
npm start
```

Open http://localhost:5173 in Chrome.

* Press **🌸 Play again** to watch it again.
* Press **📷 Another photo** to turn any photo into flowers.
* Drag to look around. Scroll or pinch to zoom.

No Node.js? Install the **Live Server** extension in VS Code. Right-click `index.html` and choose *Open with Live Server*.
The photo needs a server to load, so do not open the file directly from your disk.

## The photo

The garden flies into `photos/zenii.jpg`.
Put that file in the `photos` folder. If it is missing, the deploy job copies it from the Christmas site.
To use another picture, either replace that file (keep the same name) or press **📷 Another photo**.
Photos with a dark background look best.

## Make it yours

* The words at the bottom: edit `#caption` in `index.html`.
* Flower colours: edit `FLOWER_COLOURS`. The heart's border colour is `RIM_COLOUR`.
* More flowers: raise `FLOWERS` (inside the heart) or `MEADOW` (around it).
* Faster or slower blinking: change `BLINK_SPEED`.
* More butterflies: raise `BUTTERFLIES`.
* A bigger heart: change `HEART_SIZE`.
* A longer camera spiral: change `SPIRAL_TIME`.
* A sharper photo: raise `PHOTO_PETALS`.

## Credit

The garden was made by **[@arpita_techai](https://instagram.com/arpita_techai)**.
This copy changes the colours, the wording, the default photo and the phone settings.
