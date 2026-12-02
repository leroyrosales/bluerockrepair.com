# Blue Rock Repair

Static site for Blue Rock Repair, a plumbing, air conditioning, and heating company serving Zavala and Dimmit counties.

## Scripts

- `npm install` — install dependencies
- `npm run dev` — local dev server with live reload
- `npm run build` — write the production site to `dist/`
- `npm run preview` — serve the production build locally

## Deploy

Netlify builds from the repository root and publishes `dist/`. In Site configuration → Build & deploy → Build settings, leave **Base directory** empty. The build command is `npm run build` and the publish directory is `dist`, which matches `netlify.toml`.

`dist/` is created by the build and is not in the repo. Setting it as the base directory makes the build fail before it starts.
