# You Are Building a CPU, Not a Casino — site package

- `you-are-building-a-cpu-not-a-casino.html`: the essay. Self-contained apart from Google Fonts (Barlow). Light and dark follow the reader's system setting. Same design as `hold-this-until-i-ask.html`.
- `blocks/`: interactive simulations, embedded in the essay as iframes with `?embed`. This essay has none yet; the folder is kept so every essay in the series has the same layout.
- `img/`: essay images as JPEG. They are 1500 px wide, and the coda is 1600 px. `hero.jpg` is the title image and the Open Graph image.
- `media/`: GIFs and feed videos for posts. None yet.

Keep the folder structure; paths are relative. The Open Graph image tag points at `img/hero.jpg` relative to the page; make it absolute once the page has its URL.
