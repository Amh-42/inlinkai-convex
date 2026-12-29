<div align="center">

<img src=".github/banner.svg" alt="inlinkai-convex: An unmodified copy of the Convex SaaS starter template" width="100%">

<h3>A saved copy of the open source Convex SaaS starter: Convex, Vite, Stripe and Resend.</h3>

<p>
<a href="#run-it">Run it</a> ·
<a href="#credits">Credits</a>
</p>

<p>
<img src="https://img.shields.io/badge/Licence-MIT-16a34a?style=flat-square" alt="Licence: MIT">
<img src="https://img.shields.io/badge/Backend-Convex-ee342f?style=flat-square" alt="Backend: Convex">
<img src="https://img.shields.io/badge/Frontend-React%2018-149eca?style=flat-square" alt="Frontend: React 18">
</p>

</div>

---

This repository holds the **Convex SaaS** template as a starting point. Despite its name, it contains no InlinkAI specific code: titles, plans and copy are still the template's own.

## Included by the template

Email code and social sign in, Stripe subscriptions with a webhook, file uploads, email with React Email, light and dark themes, English and Spanish translations, and TanStack Router pages for login, onboarding, dashboard and billing.

## Run it

```bash
npm install
npm run dev        # Vite and convex dev together
npm run build
npm run typecheck
```

Backend variables, set on the Convex deployment: `AUTH_RESEND_KEY`, `AUTH_EMAIL`, `HOST_URL`, `SITE_URL`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`.

## Repository

```text
convex/    schema, auth, Stripe, HTTP webhook, email
src/       routes and UI components
public/    images and translation files
docs/      template documentation
```

The original template README is kept in [README_orig.md](README_orig.md).

## Credits

The template is [get-convex/convex-saas](https://github.com/get-convex/convex-saas), a port of [Remix SaaS](https://github.com/dev-xo/remix-saas) by [Daniel Kanem](https://twitter.com/DanielKanem).

## License

MIT, copyright Remix SaaS. See [LICENSE](LICENSE).

<div align="center"><br><sub>Template · Saved · Unchanged</sub></div>
