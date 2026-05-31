# WAYVA Legal Documents

This folder contains the canonical legal documents for WAYVA. They are the **source of truth** — the in-app versions (`wayva_app/lib/features/legal/legal_content.dart`) should be kept in sync with these files before each release.

## Documents

| File | Purpose | Required for app stores? |
|---|---|---|
| [privacy-policy.md](./privacy-policy.md) | Privacy Policy — what data we collect, why, and your rights | **Yes** — Google Play and Apple App Store both require a public URL |
| [terms-of-service.md](./terms-of-service.md) | Terms of Service | Yes — required by Apple, strongly recommended by Google |

> Before submitting to the stores, replace placeholder contact emails (`privacy@wayva.app`, `support@wayva.app`, `hello@wayva.app`, `security@wayva.app`) with your real ones, and replace the postal address placeholder.

---

## Publishing to GitHub Pages

Google Play (and Apple) require a **publicly accessible HTTPS URL** for the Privacy Policy. The cleanest way to publish these is via GitHub Pages.

### Option A — Quick (raw GitHub URL, no Pages setup)

If your repo is public, you can use the raw rendered URL directly:

```
https://github.com/<your-username>/wayva/blob/main/legal/privacy-policy.md
```

This works but renders inside GitHub's chrome. Apple and Google accept it; it's just less polished.

### Option B — GitHub Pages (recommended)

This gives you clean URLs like `https://<username>.github.io/wayva/privacy-policy`.

1. Push the `legal/` folder to your repo on a public branch (typically `main`).

2. Go to **GitHub → your repo → Settings → Pages**.

3. Under **Source**, pick:
   - **Branch:** `main`
   - **Folder:** `/legal` (or `/docs` if you prefer to copy them there)
   - Click **Save**.

4. GitHub will publish in 1–2 minutes. Your URLs will be:

   ```
   https://<username>.github.io/wayva/privacy-policy
   https://<username>.github.io/wayva/terms-of-service
   ```

   (Hyphens, no `.md` — GitHub Pages serves rendered HTML.)

5. **Use the privacy URL in your Play Console listing** under *Store Listing → Privacy Policy*.

### Option C — Custom domain

If you own `wayva.app`, you can point a subdomain at GitHub Pages and get pretty URLs like `https://wayva.app/privacy`:

1. In your DNS, add a CNAME from `wayva.app` (or `legal.wayva.app`) to `<username>.github.io`.
2. In **Settings → Pages**, enter the custom domain and tick **Enforce HTTPS**.

---

## Pre-launch Checklist

Before submitting to Google Play:

- [ ] Replace placeholder emails with your real ones across both docs.
- [ ] Add your real postal address in the Privacy Policy.
- [ ] If you have a registered company, add its legal name.
- [ ] If your data is stored in a specific region (e.g. Supabase EU-Frankfurt), state it explicitly in §7.
- [ ] If you add or remove sub-processors, update §6.2 of the Privacy Policy.
- [ ] Publish via GitHub Pages (or your own host).
- [ ] Test the URL in an incognito window — it must load without authentication.
- [ ] Paste the URL into Play Console → Store presence → Main store listing → Privacy Policy.
- [ ] Also fill in the Play Console **Data Safety form** using §4 of the Privacy Policy as your source.

> **Important:** Do *not* claim "no data collected" on the Data Safety form. That contradicts the Privacy Policy and Google will reject the submission.

---

## Keeping In-app Copies in Sync

The in-app legal screens render text from:

```
wayva_app/lib/features/legal/legal_content.dart
```

That file currently holds shorter boilerplate. When you make changes to the canonical `legal/*.md` files, copy the updated text into `legal_content.dart` strings before the next release. A future tooling task could automate this — for now it's manual.
