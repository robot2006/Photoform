# Photoform

**English** | [Magyar](README_HU.md)

Every pixel of the first image is rearranged to resemble the second image. Nothing is cropped from either image — the exact same pixels simply move to new places.

![Photoform demo: a sunset landscape turning into Iron Man](docs/demo.gif)

## Try it now

**[robot2006.github.io/Photoform](https://robot2006.github.io/Photoform/)** — runs entirely in your browser, no install, no upload. Your images never leave your device.

You can also just open `index.html` locally; it is a single self-contained file with no dependencies.

## How it works

1. **Build from this** — pick the source image whose pixels will be reused.
2. **Turn into this** — pick the target image it should resemble.
3. Photoform pairs up pixels by colour and position (a similarity slider controls the trade-off: low values keep pixels near home, 100% is a pure colour match).
4. Press **Play** to watch the pixels fly to their new places, or **Reverse** to fly them back.
5. Save the result as a PNG, or record the whole transformation as a video (MP4/WebM, depending on the browser).

## Features

- Single HTML file, zero dependencies, works offline
- Hungarian / English interface with a HU/EN toggle (remembers your choice)
- Similarity slider from "stay close" to "exact colour match"
- Adjustable animation length (10–60 s), forward and reverse playback
- Save the final image as PNG (share sheet on mobile)
- Record the transformation as a video
- Light and dark mode following your system setting
- Pixel matching runs in a Web Worker, so the page stays responsive

## Example images

The demo above transforms a sunset landscape ([`docs/example-a.jpg`](docs/example-a.jpg)) into Iron Man ([`docs/example-b.jpg`](docs/example-b.jpg)) using only the landscape's own pixels. Both photos are cropped and resized for the demo.

Photo credits:

- Landscape: [Sunset over the Praek Tuek Chhu river, Kampot, Cambodia](https://commons.wikimedia.org/wiki/File:2016_Kampot,_Zach%C3%B3d_s%C5%82o%C5%84ca_nad_rzek%C4%85_Praek_Tuek_Chhu_(07).jpg) by Marcin Konsek, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0).
- Iron Man cosplay: [Cosplay of Iron Man Expotaku](https://commons.wikimedia.org/wiki/File:Cosplay_of_Iron_Man_Expotaku.jpg) by Alvaro Marques Hijazo, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0).

## License

[MIT](LICENSE)
