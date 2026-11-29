# MiniFlix movie library

This folder is served by MiniFlix from:

`https://raw.githubusercontent.com/BlazeBinky/Movies/main/movies/`

## Files

- `index.json`: movie catalog. The website reads its `movies` array and loads each named JSON file from this folder.
- `test-30-minute.json`: a self-contained frame-animation test with 1,800 frames at 1 FPS, for a total run of 30 minutes.
- `schema.json`: a basic JSON Schema for the movie format.

## Movie JSON format

Frame-animation files contain metadata at the top level and a `frames` array. Each frame has `width`, `height`, and `pixels`. Pixels are row-major RGBA bytes, so the array length must equal `width * height * 4`.

Useful metadata fields:

- `title`, `author`, `description`, `tags`, and `thumbnail`
- `fps`: playback frames per second
- `duration_seconds`: intended runtime
- `frame_count`: number of frames
- `loop`: whether the movie is intended to loop
- `audio`: optional embedded audio object with `data` (base64) and `mime`

## Important note about the current MiniFlix player

The supplied `player.js` currently loops every frame animation forever because it increments the frame index using modulo (`% frames.length`). It also does not use the `duration_seconds` or `loop` metadata. As written, the 30-minute test's 1,800-frame sequence will repeat after 30 minutes instead of stopping.

To make frame animations play once and stop at the end, replace the `drawFrame()` / interval section inside `playFrameAnimation(json)` with this:

```js
function drawFrame(index) {
    const f = frames[index];
    const imgData = new ImageData(new Uint8ClampedArray(f.pixels), f.width, f.height);
    ctx.putImageData(imgData, 0, 0);
}

drawFrame(0);
frameIndex = 1;

frameTimer = setInterval(() => {
    if (frameIndex >= frames.length) {
        clearInterval(frameTimer);
        return;
    }
    drawFrame(frameIndex);
    frameIndex++;
}, frameDuration);
```

Also add this to the page's `#playerCanvas` CSS so the small diagnostic image scales to the player window:

```css
#playerCanvas {
    width: min(90vw, 960px);
    height: auto;
    image-rendering: pixelated;
}
```

The current Play/Pause/Stop/seek buttons only control `audioElement`; they do not control frame animation timing. A full frame-animation control bar needs those functions to pause, resume, reset, and seek the animation timer as well.
