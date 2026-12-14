# Phani & Yamini – wedding site

Static site. Host the folder anywhere (Netlify, Vercel, Cloudflare Pages, GitHub Pages). No build step.

## Files to add (missing files fall back to a navy gradient)

```
assets/
  img/   hero-poster.jpg  teaser-poster.jpg  song-poster.jpg  p1.jpg … p6.jpg
  video/ hero.mp4  hero.webm  teaser.mp4  song.mp4
```

| File | Spec |
|---|---|
| hero.mp4 / hero.webm | 8–12 s seamless loop, vertical 9:16, no audio, under 3 MB |
| hero-poster.jpg | first frame of hero, 1080×1920, under 150 KB |
| teaser.mp4, song.mp4 | vertical 9:16 (any ratio works, it crops to fill), 720p, with audio |
| p1–p6.jpg | Portrait, about 3:4 (660×900 or larger, 1080×1470 max), under 200 KB each. Shown as a swipe-card stack |

## Compress with ffmpeg

```bash
# hero (silent, small, fast-start)
ffmpeg -i in.mp4 -an -vf "scale=720:-2,fps=24" -c:v libx264 -crf 28 -preset slow -movflags +faststart assets/video/hero.mp4
ffmpeg -i in.mp4 -an -vf "scale=720:-2,fps=24" -c:v libvpx-vp9 -crf 36 -b:v 0 assets/video/hero.webm
# teaser / song (with audio)
ffmpeg -i in.mp4 -vf "scale=720:-2" -c:v libx264 -crf 26 -c:a aac -b:a 128k -movflags +faststart assets/video/song.mp4
# images
ffmpeg -i in.jpg -vf scale=1080:-2 -q:v 4 assets/img/p1.jpg
```

## Edit

- Names, dates, venues, parents: plain text in `index.html`.
- Countdown target: `var T=new Date('2026-12-20T04:36:00+05:30')` (the muhurtham is 4:36 on Saturday night, i.e. early Sunday).
- Map links: replace the `?q=` text with each venue's exact Google Maps share link.
- Colours: CSS variables at the top of `<style>`.

## Behaviour notes

- Hero video autoplays muted and inline; if the browser blocks it, the poster stays.
- Hero video is skipped on Data Saver and reduced-motion; those users get the poster only.
- Teaser and song load only near the viewport and play with sound on tap; only one plays at a time.
- Animations use only transform and opacity (plus clip-path for image reveals).
