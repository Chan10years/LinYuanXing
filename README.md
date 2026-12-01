English | [中文](./README_ZH.md)

# Lin Yuan Xing (临渊行)

**[Live Exhibition](https://linyuanxingwebsite.netlify.app/)** · **[Three-Minute Tour](https://linyuanxingwebsite.netlify.app/demo.html)** · [Trailer](https://linyuanxingwebsite.netlify.app/#pv)

Lin Yuan Xing is a digital exhibition for an original Chinese dark-fantasy game concept. The Netlify site presents trailers, character profiles, story archives, and map clues. The exhibition received Third Prize in the Hainan Division of the 14th Future Designer NCDA (2026).

**Core workflow.** The HTML, CSS, and JavaScript site takes visitors from the homepage and guided tour to character dossiers, story files, and a filterable world archive.

**My Role & Scope.** I led the exhibition website's information architecture, development, and deployment with ChatGPT and Codex assistance. The trailers and character footage document the separate team Unreal Engine prototype.

## Current Limitations

- The public submission is a static exhibition. The interest and archive-login pages are placeholders.
- Game interaction is represented by recorded footage and design material on the website.

## Run Locally

From the repository root, run `python -m http.server 8000`, then open [the local homepage](http://localhost:8000/). The site uses plain HTML, CSS, and JavaScript and serves directly from the repository root. Run `git lfs pull` if your checkout contains a Git LFS pointer for the trailer.

## Code Map

- **Review path.** [Homepage source](./index.html) · [Guided tour source](./demo.html)
- **Exhibition pages.** [Character dossiers](./characters.html) · [Story archives](./archive.html) · [World archive](./archives.html)
- **Shared presentation.** [Styles](./style.css) · [Browser interactions](./script.js)
- **Project notes.** [Case study](./docs/project-case-study.md) · [Stage log](./docs/stage-log.md) · [Asset notes](./docs/asset-notes.md) · [Stage 1A notes](./docs/stage-one-notes.md)
