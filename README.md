# portfolio
Personal Art Portfolio


# Landing page
Header: your name (returns home), "Explore" and "Menu".
Carousel: one card per project, looping endlessly, with the title and 2–3 lines below.
Click: an overlay opens with the project details. It should have its own web address, so you can send someone a single project and the back button works. SvelteKit supports this.
Phone: swipe, with one large card and a glimpse of the next to show there's more.
Accessibility: keyboard control, image descriptions, and no automatic motion for people who have reduced motion turned on.

# Image formats
What to prepare: high-quality JPG, or PNG where you need transparency, about 2400–3000 px on the long side, in sRGB colour.
What visitors get: smaller AVIF or WebP versions in several sizes, generated automatically when the site is built.
Logos and line drawings: SVG.
Moving work: short, muted MP4 or WebM with a still preview image, not GIF.
Cropping: choose one shape for all cards. I'd suggest 4:5 portrait.

# Performance (Keeping it fast)
Load the first visible images immediately and the rest as they approach.
Aim for under about 200 KB per card image.
Reserve each image's space so the layout doesn't jump.
Use no more than two font files to start.
Load project details and videos only when someone is about to open them.
Test on a real phone over mobile data, not just your laptop.

# Order of work
1. Content and visual direction
2. Wireframes for phone and desktop
3. Header and carousel
4. Project overlay
5. Explore whiteboard
6. Other pages, testing and launch


I want ==>	How we'll do it
- Smooth performance: Pre-built pages, resized images, lightweight animation
- Easy new projects: Copy a project folder, swap the images, fill in the text; the card appears automatically
- One-line design changes: Colours, fonts and spacing are named once in a central theme file and reused everywhere
- Dark mode later: Add a second set of colours under the same names, plus a switch
- Search later: Titles and tags are stored consistently from the start, so search can use them
