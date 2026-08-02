# Deploy SSU Australia on Cloudflare Pages

## 1. Local installation

Run `npm install`, then use `npm run dev` for development, `npm run build` for production and `npm run preview` to check the production build.

## 2. GitHub setup

Create a new GitHub repository, then run:

```bash
git init
git add .
git commit -m "Build SSU Australia website"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

## 3. Cloudflare Pages deployment

Create or sign in to Cloudflare, open **Workers & Pages**, select **Create**, then **Pages**, and connect to Git. Authorise GitHub and select the repository. Use production branch `main`, framework preset **Vite**, build command `npm run build`, and build output directory `dist`. Deploy. Future pushes to `main` redeploy automatically.

## 4. Domain connection

In Workers & Pages → the SSU Australia project → Custom domains, add `ssuaustralia.com` and `www.ssuaustralia.com`. Add the apex domain to Cloudflare and change the registrar nameservers to the Cloudflare nameservers shown in its dashboard. Set `https://ssuaustralia.com` as canonical and redirect `https://www.ssuaustralia.com` to it. Redirect the Pages production address to the custom domain where practical. DNS propagation can take time.

## 5. Professional email

The contact email is currently intentionally blank until finalised. Create or route the chosen address separately; Cloudflare Pages does not host an email inbox. Enter it in `src/site-config.ts`.

## 6. Contact form

With no endpoint, the form creates a pre-filled email once a contact email is configured. To use a hosted form later, add its approved endpoint in `site-config.ts`. Never add paid dependencies or commit secret API keys.

## 7. Launch checklist

- Confirm the affiliate relationship and permission to use SDM’s name.
- Enter the final contact email and other placeholders.
- Check links, privacy and terms pages, form, mobile menu and keyboard navigation.
- Run Lighthouse and confirm HTTPS, canonical redirects and custom domain.
- Confirm there is no unapproved SDM logo or unsupported financial claim.
