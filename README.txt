ATHUL & ANJALI — WEDDING RECEPTION INVITATION

Live site (GitHub Pages): https://ashiqsabith123.github.io/athul-anjali-wedding/

DEPLOYING
- Every push to the "main" branch is published automatically by
  .github/workflows/jekyll-gh-pages.yml (Settings > Pages > Source must be "GitHub Actions").
- Everything is static and uses relative paths (assets/...), so it works on GitHub Pages
  and when opening index.html straight from disk. File names are case-sensitive on GitHub.
- When the link is shared on WhatsApp/Telegram/Facebook, assets/share-card.jpg is used as
  the preview image. WhatsApp caches previews, so changes can take a while to show.

FILES
- index.html                 the whole invitation (HTML, CSS and JS in one file)
- assets/floral-border.*     hanging floral garland (transparent PNG + WebP)
- assets/wedding-couple.*    mandap and couple illustration (transparent PNG + WebP)
- assets/share-card.jpg      1200x630 link-preview image
- assets/music.mp3           OPTIONAL — see "Music" below

MUSIC
- Songs are streamed through YouTube's own embedded player (kept invisible); no song files are
  stored in this repo. The FIRST song in the SONGS list in index.html is what guests hear:
      const SONGS = [
        { id: 'f6NeP3Czazk', start: 0,  title: 'Vaibhavam · Agam' },
        { id: 'ptwUYrguUI8', start: 0,  title: 'Pesamale · Siri Xander' },
        { id: 'o8p0kc2FBzo', start: 0,  title: 'Wedding Bells · A.R. Rahman' },
        { id: 'g5WZLO8BAC8', start: 29, title: 'Tere Vaaste · Sachin–Jigar' }
      ];
  id = the code after "v=" (or after youtu.be/) in the YouTube link, start = second to start
  from. The song loops back to "start" when it ends. To pick the final song, move it to the top.
- TRYING SONGS: open the live site with ?test at the end, e.g.
      https://ashiqsabith123.github.io/athul-anjali-wedding/?test
  A small "Music tester" panel appears (only for that link). Tap a song to switch instantly,
  or paste any YouTube link (+ optional start second) and press Play. It also says if a video's
  owner doesn't allow it on other websites. "Copy a link that plays this song" gives a link
  (…/?song=<id>&start=<s>) you can send to family; it plays that song, without the panel.
- Phones and browsers only allow sound after the first tap, so the music starts when the guest
  taps "Open Invitation" (or whatever they tap first). The round button at the bottom-right pauses
  and resumes it. Music pauses when the guest switches apps and resumes when they come back.
- If YouTube is blocked or cannot start on a device, a built-in original instrumental plays
  instead (bansuri-like flute in Raag Yaman, tanpura, strings, santoor and dadra-taal tabla).
- If you have a licensed MP3, put it at  assets/music.mp3  (exact name, lower case) and push.
  It is then used instead of YouTube and is the most reliable option on iPhones.
- Test songs on the live GitHub Pages site. Some labels (e.g. T-Series) block their videos on
  local addresses, so opening index.html from disk or localhost may play the built-in melody.

EFFECTS
Curtain-opening cover with a heart burst, swaying floral garland, falling petals, rising hearts,
golden sparkles, shimmer on the names, glowing halo behind the couple, hand-drawn heart,
handwritten signature, card sheen and countdown ticks. Tapping anywhere sends up little hearts.
All motion is switched off for visitors who have "reduce motion" enabled on their device.
