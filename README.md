# Jarosław Niciejewski – Portfolio

Interactive UX/UI design portfolio: a hero section, nine project sections and "View usecase" pop-ups
with detailed slides for Svitzer, Wolters Kluwer, Aris Global, Equinix and Equiniti.

Static site – no build step. Open `index.html` in a browser or publish the repository with GitHub Pages.

## Structure

```
index.html                 Page markup (hero, About / contact, pop-up container)
assets/
  css/style.css            All styles
  js/main.js               Project data, pop-up slides and navigation
  js/images.js             Image path map used by main.js
  images/
    hero/                  Hero photo
    projects/              Project card images (one per project)
    usecases/
      svitzer/             Pop-up slide images, per project
      wolters-kluwer/
      aris-global/
      equinix/
      equiniti/
```

The project text and the pop-up slide layouts live in `assets/js/main.js`
(`P` = projects, `UCM`/`UCH`/`UCF_*` = pop-up titles, texts and slides).
