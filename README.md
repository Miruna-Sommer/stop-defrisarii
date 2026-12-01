# 🌲 Stop defrișării — landing page

A one-page website against illegal deforestation in Romania, built with **HTML and CSS only — no JavaScript**.
It explains what we lose when forests disappear, how anyone can check a timber truck and report illegal logging,
and invites visitors to make a pledge and sign up as volunteers.

**🔗 Live site: [miruna-sommer.github.io/stop-defrisarii](https://miruna-sommer.github.io/stop-defrisarii/)**

![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![No JavaScript](https://img.shields.io/badge/JavaScript-none-lightgrey)
![Responsive](https://img.shields.io/badge/responsive-phone%20%26%20desktop-brightgreen)

![Desktop view](docs/desktop-hero.jpg)

## 🌱 The highlight: a pledge that grows a forest

Every pledge you tick grows a fir tree where a stump used to be — and a counter shows how many trees your forest has.
It's all done in CSS: hidden checkboxes, the `:checked` selector, CSS counters and transitions.

<p align="center">
  <img src="docs/pledge-animation.gif" alt="Ticking the pledges grows fir trees" width="760">
</p>

## ✨ CSS techniques used

| Feature | How it's made |
|---------|---------------|
| Growing trees | `transform: scaleY(0 → 1)` with a bouncy `cubic-bezier` transition, triggered by `#p1:checked ~ .forest .t1` |
| Swaying trees | `@keyframes sway` — the crown rotates ±1.5° forever |
| Tree counter | `counter-reset` / `counter-increment` on checked boxes, shown with `content: counter(brazi)` |
| Fir trees, logo and stumps | drawn with `clip-path: polygon(...)` and gradients — no image files |
| Trail mark on the trunk | the red-white-red Romanian hiking sign, made with `linear-gradient` |
| Hamburger menu | checkbox hack: the three lines turn into an ✕, the menu slides open with `max-height` |
| Layout | CSS Grid (`repeat(auto-fit, minmax(240px, 1fr))`) and Flexbox |
| Form feedback | green / red borders with `:valid` and `:invalid:not(:placeholder-shown)` |
| Hover effects | buttons and cards lift with `transform: translateY()` |
| Accessibility | `:focus-visible` outlines, real `<label>`s, alt texts, `prefers-reduced-motion` turns animations off |

## 📱 Works on phone and desktop

| Steps section (desktop) | Menu on a phone |
|:---:|:---:|
| <img src="docs/steps.jpg" width="520"> | <img src="docs/mobile-menu.jpg" width="230"> |

Below 900 px the page switches to one column, the menu becomes a hamburger button
and the pledge forest moves under the list.

## 📂 Structure

```
index.html        the page
css/style.css     all the styling and animations
images/           photos (Pixabay)
docs/             screenshots for this README
```

To run it locally, just open `index.html` in a browser.

## 📸 Credits

Photos by jplenio, pixel2013, jerzygorecki, tama66, wonderlandwoo and 1290go on [Pixabay](https://pixabay.com/).
Fonts: Merriweather and Oswald from Google Fonts.

---

Made by **Miruna Maria Sommer** — [GitHub](https://github.com/Miruna-Sommer) · [LinkedIn](https://www.linkedin.com/in/miruna-sommer-007601444/)
