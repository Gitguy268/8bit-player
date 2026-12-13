<div align="center">

# 8-Bit Player

A chunky 8-bit stage and turntable player for your own audio files, in plain HTML.

</div>

There are two pages: `index.html` (the stage and turntable) and `vinyl-8bit.html` (a vinyl record player).

<!-- live-links -->
**Live:** [gitguy268.github.io/8bit-player](https://gitguy268.github.io/8bit-player/) · [8bit-player.vercel.app](https://8bit-player.vercel.app)
<!-- /live-links -->

<!-- run-steps:start -->
## Run it locally, step by step

1. **Get the code:**

   ```sh
   git clone https://github.com/Gitguy268/8bit-player.git
   cd 8bit-player
   ```

2. **Open `index.html`** by double-clicking it. There is nothing to install or build.
<!-- run-steps:end -->

## Play albums from Vinyl Shelf

[Vinyl Shelf](https://github.com/Gitguy268/vinyl-shelf) is a 3D record shelf over your music folder. Pull out an album and it plays on either page: the shelf opens it with `?shelf` and hands the album over with the [vinyl-shelf/1 protocol](https://github.com/Gitguy268/vinyl-shelf/blob/main/docs/PROTOCOL.md). The album plays beside your saved library and never enters it.

## Licence

See [LICENSE](LICENSE).

## Offline tag repair

New local imports use the compact [Tag-rep-0.2B](https://github.com/Gitguy268/Tag-rep-0.2B) model.
Before importing, press **Alt+Shift+M** (Option+Shift+M on Mac) and choose
[tag-rep.tr4](https://huggingface.co/Lucasgitguy-co/Tag-rep-0.2B/resolve/main/tag-rep.tr4)
to use the full model for this tab. The player reads the file locally. It never writes
to the source audio. Existing cached entries are unchanged. Ambiguous text can be
misread. Tag-rep code and weights are covered by [Apache 2.0](LICENSE-Tag-rep.txt).
