# SSU Australia

Public-facing institutional introduction website for SSU Australia. It uses Vite, vanilla TypeScript, semantic HTML and modern CSS.

## Local use

`npm install` · `npm run dev` · `npm run build` · `npm run preview`

## Configuration and copy

Update `src/site-config.ts` before launch. Empty configuration values are deliberately not shown. Page copy is in `src/main.ts`; styles are in `src/styles.css`.

With no form endpoint, the contact form opens a pre-filled email only after `contactEmail` is entered. With an approved endpoint, enter it in `formEndpoint`; no data is stored locally. Do not commit secrets.

The website is a general-information template. Confirm the affiliate relationship, SDM naming permission and all legal/compliance wording before publication.
