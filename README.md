# beacon-site

Static public site for apps under **dineshkaliki.com**.

Layout (add a folder per app later):

| Path | App |
|---|---|
| `/beacon/privacy/` | **Beacon** privacy policy (Play Console URL) |
| `/some-future-app/privacy/` | next app |

**Beacon Play URL:** https://dineshkaliki.com/beacon/privacy/

No GitHub Pro required. Free public repo + GitHub Pages + custom domain.

## What’s in this repo

| Path | Purpose |
|---|---|
| `index.html` | Redirects to `/beacon/privacy/` |
| `beacon/privacy/index.html` | Beacon privacy policy |
| `privacy/index.html` | Redirect from old `/privacy/` path |
| `CNAME` | `dineshkaliki.com` |

## Pages / DNS

Already configured if you followed the earlier setup. After edits: commit + `git push`, wait a minute, then open the URL above.

Cloudflare A records for `@` → GitHub IPs, **DNS only** (grey cloud).  
`www` CNAME → `diniiidinesh.github.io`, **DNS only**.

## Edit later

Change `beacon/privacy/index.html`, commit, push.
