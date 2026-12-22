# Dev Log — Closet Color Lab

## 15 Dec 2026 — Setup
**What I built:** Made project folders, searched for 6 outfit photos and uploaded them, did the first Git commit, made the HTML skeleton linked to CSS and JS.

**What did I learn:** 
- Refreshed my git basics (init, add, commit, log). 
- Empty folders aren't tracked by Git. 
- Browsers show a favicon 404 until you add one.

**Bugs in my project:**
- I named the photos "outfit 1.jpg" (with spaces) -> renamed them to outfit-1.jpg, because spaces and capital letters break links on a live server.

**Decisions for future:** I will be making a plain version first using HTML/CSS/JS, no framework, so I learn the basics first.

**My todo:** Finish the homepage.

## 20 Dec 2026 — Home page
**What did I build:** Design system (CSS variables), navbar, hero, How it works, Palette of the week band, footer. Got the Home page complete.

**What did I learn:**
- Box model: with box-sizing: border-box, padding sits inside the width.
- Flexbox for rows (navbar, buttons, footer); Grid for columns and equal cards (hero, steps, palette).
- Specificity: tag + class beats a class alone, regardless of the order.

**Bugs in my project:**
- I noticed that my padding made no changes. Researched and learned -> `section.block` was more specific than writing only`.block-tight` -> I changed it to `section.block-tight` -> found it when I inspected my code.
- On refreshing my website i saw that the swatch borders stayed white in the dark band -> Noticed that I wrote `background-color` instead of `border-color` -> found by inspecting the swatch.
- Also the band text colour didn't apply -> Made a silly mistake -> I wrote `columns:` instead of `color:` -> DevTools showed the line as invalid.
- Palette didn't lay out (spelling mistake) -> My HTML said `pallete` and CSS said `.palette`.

**Decisions for future:**
- Will be using grid for the 3 step cards so they stay equal width regradess of the text.
- `object-fit: contain` for outfit photos so shoes and accessories never get cropped.
- I also added GitHub and LinkedIn in the footer; Decided to put LeetCode on the About page.
- I chose 3 signature features for later versions: Navratri colour calendar, click-to-copy hex codes in the good verson and thelater version to include  colour-blind preview.

**My todo:** Copy navbar and footer into lab, closet and about pages.