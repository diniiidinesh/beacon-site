# beacon-site

Static public site for **Beacon** (the Android app) — privacy policy for Google Play.

**Target URL:** https://dineshkaliki.com/privacy/

No GitHub Pro/Premium required. A **free** public GitHub repo + GitHub Pages + your custom domain is enough.

## What’s in this repo

| Path | Purpose |
|---|---|
| `index.html` | Redirects to `/privacy/` |
| `privacy/index.html` | Privacy policy (Play Console URL) |
| `CNAME` | Tells GitHub Pages to serve `dineshkaliki.com` |

## One-time setup (you)

### 1. Push this repo to GitHub (public)

```powershell
cd c:\Users\maury\beacon-site
gh auth login
gh repo create beacon-site --public --source=. --remote=origin --push
```

(Or create an empty public repo on github.com named `beacon-site`, then `git remote add origin …` and `git push -u origin master` / `main`.)

### 2. Enable GitHub Pages

Repo → **Settings** → **Pages**:

- Source: **Deploy from a branch**
- Branch: `main` (or `master`) / folder: **/ (root)**
- Save

Wait 1–2 minutes. Temporary URL will look like:
`https://<your-username>.github.io/beacon-site/privacy/`

### 3. Point your domain at GitHub Pages

At your domain registrar (wherever you bought `dineshkaliki.com`), add:

**If using the apex domain `dineshkaliki.com`:**

| Type | Name | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |

**Optional www:**

| Type | Name | Value |
|---|---|---|
| CNAME | `www` | `<your-username>.github.io` |

Then in GitHub Pages settings, set **Custom domain** to `dineshkaliki.com` and enable **Enforce HTTPS** once the certificate is ready (can take up to ~24h after DNS propagates).

### 4. Verify

Open an **incognito** window:

1. https://dineshkaliki.com/privacy/
2. Confirm no login wall
3. Paste that URL into Play Console → App content → Privacy policy
4. Tell the app repo to set `privacyPolicyUrl` in `lib/brand.dart` to the same URL

## Edit later

Change `privacy/index.html`, commit, push — Pages updates in a minute or two.

Source of truth in the app repo (markdown): `why_did_i_unlock/docs/PRIVACY_POLICY.md`
