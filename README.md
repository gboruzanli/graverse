# Graverse

Understanding Communities in Graph-Structured Systems

Graverse is a research lab focusing on community detection in complex networks, integrating graph theory with modern AI methods.

## Research Focus
- Community Detection
- Overlapping Communities
- Temporal Networks
- Graph Representation Learning

## Website
https://beta.graverse.org (beta; the site is marked `noindex` until it moves to its final domain)

## Development
```bash
npm install
npm run dev        # local dev server
npm run lint        # ESLint
npm run typecheck   # tsc --noEmit
npm run build       # static export -> out/
```

To enable the contact form, copy `.env.example` to `.env.local` and set
`NEXT_PUBLIC_FORMSPREE_ENDPOINT` to a Formspree form endpoint.

## Deployment
Pushing to `main` builds the site and pushes the static export to the
`gh-pages` branch via `.github/workflows/deploy.yml`. The repository's
**Settings → Pages → Source** must be "Deploy from a branch", with the branch
set to `gh-pages` / `(root)`. The custom domain is served from `public/CNAME`,
which is copied into the published output at build time.

## License
The source code is MIT-licensed (see `LICENSE`). Research content —
publications, posters, and brand assets — is not covered by that license and
remains the property of its respective authors.
