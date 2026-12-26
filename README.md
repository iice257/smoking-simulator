# What one inhale does

A smoking simulator that's really a combustion sim. Hold to inhale and watch heat, oxygen and char decide what glows. Hold too long and it tells you to let go.

**Live:** https://smoking-simulator.kingsleyaremu.com

![The ember mid-inhale, in cutaway](og.jpg)

## What's simulated

A flat slice through the roll is solved 120 times a second for temperature, oxygen, moisture, plant matter and char. Nobody drew the ember: it glows wherever the slice is hot enough.

- **On a draw,** air enters mostly at the paper's burn line, so the edge flares and vapour is pulled down through the packing.
- **Between puffs,** it smoulders with no flame, and burnt-out ash breaks off by itself.
- **Temperatures** were tuned against published probe readings (about 700 to 800 °C at rest, 800 to 900 °C during a puff). The model rests around 650 to 800 °C and peaks around 920 to 970 °C, so it runs a little hot.

The smoke outside, the exhale, the sparks, the air streaks, the falling ash and the moon are artistic. Between puffs it burns roughly four times faster than a real cigarette.

## Run it

It's one HTML file with WebGL and no dependencies or build step. The audio is fetched, so serve the folder instead of opening the file directly:

```sh
npx serve .
```

Space or press and hold to inhale. Double tap to leave clean view.

## Sources

- Temperatures: [Nature 247, 1974](https://www.nature.com/nature/journal/v247/n5440/abs/247405a0.html)
- Edge flares: [Liu and Woodcock, infrared study](https://reference-global.com/download/article/10.2478/cttr-2013-0739.pdf)
- Sound: public-domain (CC0) Freesound recordings by sagetyrtle, SoundCollectah, kingsrow, Vurca, cidchili and rayjensen, from the [ESC-50](https://github.com/karolpiczak/ESC-50) collection, edited to follow the ember

Built with AI.
