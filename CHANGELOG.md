# Changelog

A plain-language record of every update pushed to this repo. The newest entry is at the top.

- **Live preview:** https://purplebug-uiuxdesign.github.io/Metro-Pacific-Health/
- **Figma file:** https://www.figma.com/design/glIQTn0urOUsmJa5ddZhDD/Metro-Pacific-Health

Each entry lists what changed and why, grouped by style (Style 1 = Minimalist Swiss, Style 2 = Humanist Healthcare) and by screen (desktop or mobile). For the full technical history, see the repo's commit list and pull requests.

---

## 2026-12-10 · Chatbot review fixes

**PR #6: Chatbot copy and styling fixes**

### Both styles
- **Chat copy:** the first message now reads "Hello! Welcome to Metro Pacific Health. How can I help you today?" and every bot message is labelled "Mapee". The leftover "Mico" / "Welcome to Smicos" template copy is gone. The terms message still says "By continuing to use Smicos…", pending a decision on whose terms these are.
- **Message bubbles:** capped at 75% of the chat area's width on desktop and mobile. This replaces the fixed 210px cap.

### Style 1 · Minimalist Swiss
- **Chat banner:** sharp corners, with no rounding on the banner or its images.

---

## 2026-12-10 · Mapee chatbot and peeking hearts

**PR #5: Mapee chatbot + peeking heart graphics**

### Both styles
- **Mapee chatbot added (desktop and mobile).** A robot button in the bottom-right opens the chat. The flow follows the Figma prototype: welcome screen with campaign banner → terms (I Agree / I Refuse) → conversation. Style 1 is square-cornered with white bot bubbles; Style 2 is rounded with dark bot bubbles.
  - Desktop: the panel opens above the button and the button closes it.
  - Mobile: the panel slides up from the bottom as a full-width sheet and the button hides while it's open. The ×, Mapee's avatar or a tap outside closes it.
  - Not from Figma: the welcome banner rotates through the 3 campaign banners every 5 seconds, "I Refuse" returns to the welcome screen, and typed messages get short placeholder replies.
  - The chat copy was updated in PR #6 (Mapee name and Metro Pacific Health welcome).

### Style 1 · Minimalist Swiss
- **Footer (desktop):** the heart graphic peeks in from the bottom-left and rises into place when the footer scrolls into view. The footer statement now sits directly under the logo, as in Figma.
- **Care areas section (desktop):** a heart peeks out from behind the service cards. It appears only after all the cards have finished their reveal.

### Style 2 · Humanist Healthcare
- **Footer (desktop):** the heart graphic peeks in from the bottom-left of the dark footer card.
- **"Doctors in the network" card (desktop and mobile):** a heart peeks in from the top-right corner.

---

## 2026-12-03 · Mobile heroes: one photo each

**PR #4: Mobile heroes show a single photo**

### Style 1 · Minimalist Swiss
- **Mobile hero** now shows one static photo (the scrubs close-up from desktop slide 1) with the dark fade at the bottom, matching Figma. The dots and arrows still change the headline and paragraph, but the photo stays the same so the page loads fast.

### Style 2 · Humanist Healthcare
- **Mobile hero** now shows one static building photo, cropped as in Figma, under the blue and navy tint. It still fades to white behind the logo strip.

### Both styles
- Removed the "No large photo at the top on mobile" design note, since it no longer applies.

---

## 2026-12-03 · Hero slides, mobile refinements, review fixes

**PR #2: Hero slides + mobile updates from Figma**

### Style 1 · Minimalist Swiss
- **Desktop hero is now a 3-slide carousel.** The photo crossfades and the headline and supporting line change with each slide. It has progress dots and prev/next arrows, matching the Figma frame. It advances every 6 seconds, pauses on hover or keyboard focus, and doesn't autoplay if the viewer has reduced motion turned on.
- **Slide copy.** Slides 2 and 3 use new copy written for the pitch, still to be approved:
  - "Care that's close to home." (outpatient centers)
  - "Specialists you can trust." (JCI-accredited hospitals)
- **Arrows:** both start in the default state, and hovering darkens them, as in the Figma file.
- **Spacing:** the copy and the search card always keep the 100px Figma gap. On smaller laptops the headline scales down so it stays on two lines.
- **Mobile hero:** solid blue background, no photo.
- **Mobile trust strip:** badges are 66px tall with 48px logos.
- **Mobile menu:** the top bar turns white when the menu is open. The featured block now shows a date, a "Watch the highlights" link and a hospital photo.

### Style 2 · Humanist Healthcare
- **Desktop hero photo slideshow:** the photo fades between 3 images every 5 seconds. Slides 2 and 3 match the Figma "Hero Image Options" previews (Option C, blue-hour campus; Option E, glass tower with blue sky): full-bleed, with only the white fade at the bottom.
- **Desktop logo strip:** no longer overlaps the search card on 1280–1366px laptops. The hero now grows to fit.
- **Mobile hero:** solid colour, no slideshow. One background now runs from the top bar into the accreditation strip, with a white fade behind the logos, matching Figma.
- **Mobile logo strip:** logos are grey at 60% opacity, and the logo passing the middle shows in full colour.
- **Mobile facility list:** shows 3 hospitals, then "View all".

---

## 2026-12-02 · Design notes and review fixes

**PR #1: Update homepage pitch to latest published version**

- Added **design notes**: numbered markers that explain each design decision, toggled from the preview bar (or with the D key). The notes were shortened and given simple visuals so they're quick to read.
- Applied review comments across both styles: scroll and sticky-header behaviour, hover states, staggered reveals, the hospital map's region zoom and filters, and image alignment.
- Added the **mobile preview** (a phone frame you can scroll) alongside desktop.

---

## 2026-12-02 · First upload

- First version of the two-style homepage pitch: one HTML file with a Style 1 / Style 2 toggle.

---

### How to add an entry
Each time you push, add a new section at the top in this format:

```
## YYYY-MM-DD · Short title

**PR #N: PR title**

### Style 1 · Minimalist Swiss
- What changed, and why if it isn't obvious.

### Style 2 · Humanist Healthcare
- ...
```
