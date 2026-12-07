# Podcaster

Podcaster is a static mockup of a small app for listening to technology and cybersecurity podcasts. It was built for the DIW (Diseño de Interfaces Web) course using only **HTML5 and CSS3**: no JavaScript, no CSS frameworks and no preprocessors.

The mockup has three views that share a common header:

1. **Home** (`index.html`): list of 12 podcasts in a grid, a counter badge and a search field (visual only).
2. **Podcast detail** (`podcast.html`): sidebar with the podcast info and a table with 10 episodes.
3. **Episode detail** (`episode.html`): the same sidebar, the episode description and a native HTML5 audio player.

The loading indicator in the top right corner is simulated with CSS `@keyframes`: it pulses when the page loads and fades out after about one second.

All images (real photos from Unsplash) and the audio file are hosted on Cloudinary.

## Live demo

https://julianchavezdev.github.io/podcaster/

## Folder structure

```
podcaster/
├── index.html
├── podcast.html
├── episode.html
├── css/
│   └── styles.css
├── screenshots/
│   ├── home.jpg
│   ├── podcast.jpg
│   └── episode.jpg
└── README.md
```

## How to view it

- Open `index.html` in the latest version of Google Chrome, or
- Open the folder in VS Code and use the **Live Server** extension, or
- Visit the live demo on GitHub Pages (link above).

## Features

- Semantic HTML: `header`, `main`, `aside`, `section`, `article` and `table`.
- Flexbox for the header and the sidebar + content layout, CSS Grid for the podcast grid.
- `:hover`, `:focus-visible` and `:active` states on links, cards and the search field.
- Responsive design with one breakpoint (768px): the grid goes from 4 columns to 1 and the sidebar stacks above the content.
- Colors defined with CSS variables in `:root` and class names following BEM.

## Screenshots

### Home

![Home view](screenshots/home.jpg)

### Podcast detail

![Podcast detail view](screenshots/podcast.jpg)

### Episode detail

![Episode detail view](screenshots/episode.jpg)
