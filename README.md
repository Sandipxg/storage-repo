# storage-repo

Public file storage for [AiStack](https://aistack-eight.vercel.app), served free through GitHub Pages at
`https://sandipxg.github.io/storage-repo/`.

> Everything in this repository is **public**. Only put files here that are meant to be seen by anyone
> (site media, demo videos, public assets). Never store secrets, private data or user data here.

## Layout

```
videos/skills/<skill-slug>/
  preview.mp4   720p silent loop, shown on skill cards
  video.mp4     1080p with sound, shown on the skill page
  poster.jpg    still frame shown before playback
```

Samples for the `claude-motion-skills` repo:

```
videos/claude-motion-skills/<skill>/
  index.html    page that plays all the samples
  <type>.mp4    1080p with sound
  <type>.jpg    still frame shown before playback
```

Each video in `videos/skills` is a 25-second AiStack intro made with that skill. Music credits:

- `brag-launch-video`: Music: Sascha Ende, ende.app (CC BY 4.0)
- `stickman-video-director`: Music: "Getting it Done" by Kevin MacLeod (incompetech.com), CC BY 4.0
- `pixel-art-effects`: Press Start 2P font (OFL); pixelfx and Sprite Fusion effects (MIT)

All other soundtracks were made from scratch or use sounds that need no credit.
