# MAGNOM Esports Website

Open `index.html` for the completed responsive preview. It includes the MAGNOM dark luxury visual system, multilingual switcher, Arabic RTL mode, application flow, URL safety checks, autosave, admin dashboard UI, policy sections, and social/footer areas.

## Production Next.js Notes

For deployment, move this UI into a Next.js App Router project with React, TypeScript, Tailwind CSS, Framer Motion, Supabase or Firebase, and server routes. The application API should verify Google reCAPTCHA or Cloudflare Turnstile server-side, rate limit by IP/session, enforce CSRF, sanitize inputs, validate file signatures and size, run a virus scan hook, store uploads outside public buckets, and send mail to clanmagnom@gmail.com through a server-only provider key.

No email credentials or client-side secrets are included.
