# Rubaita Younus Aurthi — personal website

Plain HTML pages. They need no build step and no installs.

| File | Page |
|---|---|
| index.html | Home (introduction) |
| education.html, experience.html, leadership.html | Education, Experience, Leadership |
| research.html | Research, with animations |
| awards.html | Awards & latest news |
| contact.html | Contact |
| blog.html | Blog & Vlog |
| post-template.html | Template for one blog or vlog post |

## Add your photos
1. Put the image in the `images/` folder, e.g. `images/me.jpg`.
2. Open the page in a text editor (VS Code, or GitHub's pencil icon) and find the box that says `Your photo` (or another photo box).
3. Replace that whole `<div data-picture-slot ...>Your photo</div>` with:
   `<img src="images/me.jpg" alt="Rubaita Younus Aurthi" style="width: 100%; aspect-ratio: 3 / 4; object-fit: cover; border-radius: 999px 999px 28px 28px">`

## Add your CV
Save your CV as `cv.pdf` in this folder. The "Download CV" button already points to it.

## Write a new post or vlog
1. Copy `post-template.html` and rename it, e.g. `pfas-kd-model.html`.
2. Replace the bracketed text, the title and the code block.
3. In `blog.html`, point one card's `href="post-template.html"` to your new file and update its title and summary.
4. Upload both files. The "Share on LinkedIn" button shares the post's own address automatically.

For a vlog, upload the video to YouTube, then click Share → Embed there and paste the `<iframe>` code where the post's cover image box is.
