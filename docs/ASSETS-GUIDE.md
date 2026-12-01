# Assets guide

Where to put each image, and how to name it, so the portfolio is easy to build and update.

> This guide lives in `docs/` on purpose. Anything inside `public/` is published on the website, so notes and private files never go there.

---

## Folder overview

```
public/images/
├── profile/                 Photos of you
├── projects/                Product Design case studies (one folder per project)
├── independent-projects/    Branding, identity, graphic design, art direction (one folder per project)
└── clients/                 Client logos (optional)
```

---

## Naming rules (apply everywhere)

1. **Lowercase only:** `cover.jpg`, not `Cover.JPG`.
2. **Hyphens, no spaces:** `onboarding-flow.png`, not `onboarding flow.png`.
3. **No accents or special characters:** `seguranca-social`, not `segurança social`; `credito-agricola`, not `crédito agrícola`.
4. **Number images in the order they appear**, using two digits so they sort correctly: `01-`, `02-` … `10-`.
5. **Describe the content after the number:** `03-payment-confirmation.png` is better than `03-screen.png` or `IMG_4821.png`.
6. **Keep names short and stable.** Renaming a file later means updating the page that uses it.

---

## 1. `profile/`: photos of you

| File | What it is | Used on |
|---|---|---|
| `portrait-main.jpg` | Main portrait: natural, warm, not corporate | Homepage hero |
| `portrait-secondary.jpg` | A second, more candid photo (e.g. at work, in a workshop) | Homepage "About" section, About page |
| `portrait-alt-01.jpg`, `portrait-alt-02.jpg` | Extra options to choose from | Optional |

- **Format:** JPG.
- **Size:** at least 2000 px on the longest side.
- **Orientation:** portrait (vertical) works best for the current layouts.
- Avoid busy backgrounds. Warm, natural light fits the visual direction.

---

## 2. `projects/`: Product Design case studies

**One folder per case study**, named with a short "slug". The slug also becomes the page address (e.g. `sarasmartins.com/product-design/seguranca-social`).

```
projects/
├── seguranca-social/
├── moey/
├── meo/
└── credito-agricola/
```

If a client has more than one project, add what the project is to the slug: `moey-onboarding`, `moey-cards`.

**Inside each project folder:**

| File | What it is |
|---|---|
| `cover.jpg` (or `.png`) | The main image shown on the homepage and work list |
| `01-<description>.png`, `02-<description>.png` … | Case study images, in reading order |
| `notes.md` *(optional)* | Your notes: captions, NDA status, what each image shows. This file is **not** published; I'll move its contents into the case study and delete it from `public/`. |

Example:

```
projects/seguranca-social/
├── cover.png
├── 01-service-overview.png
├── 02-current-journey-map.png
├── 03-form-before.png
├── 04-form-after.png
├── 05-usability-testing-photo.jpg
└── notes.md
```

**Tips:**

- **Screens:** export from Figma as PNG at **2x**. Full screens are better than cropped ones; I'll handle composition and cropping.
- **Photos** (workshops, research, team): JPG, at least 2000 px wide.
- **Before / after:** name them in pairs (`03-form-before`, `04-form-after`).
- **NDA or sensitive work:** only add images you're allowed to show publicly. Remove or blur real personal data. If in doubt, leave the image out and mention it in `notes.md`.
- No need to resize or compress. Add the best-quality version you have.

---

## 3. `independent-projects/`: branding & visual work

Same idea: **one folder per project**, named after the client or project.

```
independent-projects/
├── <client-name>/
└── <another-client>/
```

**Inside each project folder:**

| File | What it is |
|---|---|
| `cover.jpg` | Main image for the Independent Projects list and homepage section |
| `01-logo.png` or `01-logo.svg` | The logo / main mark |
| `02-<description>.jpg` … | Identity system and applications: type, colour, stationery, packaging, signage, social, mock-ups |
| `notes.md` *(optional)* | Client, year, your role, credits, a short concept description |

Example:

```
independent-projects/casa-azul/
├── cover.jpg
├── 01-logo.svg
├── 02-typography.png
├── 03-colour-palette.png
├── 04-packaging.jpg
├── 05-signage.jpg
└── notes.md
```

**Tips:**

- Mock-ups and presentation images: JPG, at least 2400 px wide.
- Logos: SVG if possible, otherwise PNG with a transparent background.
- Credit photographers or collaborators in `notes.md`.

---

## 4. `clients/`: client logos (optional)

The current design shows clients as **text** ("moey! ◦ MEO ◦ Crédito Agrícola ◦ Segurança Social"), so logos aren't required. Add them only if you'd like to use them somewhere later.

| File | Client |
|---|---|
| `moey.svg` | moey! |
| `meo.svg` | MEO |
| `credito-agricola.svg` | Crédito Agrícola |
| `seguranca-social.svg` | Segurança Social |

- **Format:** SVG preferred, otherwise PNG with a transparent background.
- If possible, add a single-colour (dark) version: `moey-mono.svg`.
- Check that you're allowed to display each brand's logo.

---

## What does NOT go in `public/images/`

- **Your CV.** It will be stored privately and only shared through the email request form, so it never goes in `public/`. Send it to me separately when we reach that step.
- **Anything confidential**: unreleased work, internal documents, real customer data.
- **Text content** (case study write-ups, bio). We'll write these in the project content files during the build. Rough notes in `notes.md` are fine for now.

---

## Quick checklist

- [ ] 1 main portrait + 1 secondary photo in `profile/`
- [ ] A folder per case study in `projects/`, each with a `cover` and numbered images
- [ ] A folder per independent project in `independent-projects/`, each with a `cover` and numbered images
- [ ] Notes (role, team, timeline, outcomes, NDA status) in each `notes.md`
- [ ] Optional: client logos in `clients/`
