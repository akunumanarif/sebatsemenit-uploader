# SebatSemenit Uploader — website

Simple static website for the Google OAuth consent screen of the
"SebatSemenit Uploader" app (Google Cloud project "My First Project",
owner rendermind87@gmail.com).

- `index.html` — Application home page. Describes what the app does.
- `privacy.html` — Application privacy policy. Discloses how the app
  accesses, uses, stores and shares Google user data (YouTube Data API v3,
  owner's own channel only).
- `style.css` — shared stylesheet. No JavaScript, no tracking.

Deploy as a static site (Netlify or GitHub Pages). The resulting URLs are
used as the Application home page and Application privacy policy link on
the OAuth consent screen, and the site's domain is added as an Authorized
domain in Google Cloud Console.
