# AmCham HTML → Vercel

Publish root is **`site/`** ([`../POLICIES.md`](../POLICIES.md)).

| Piece | Path |
| --- | --- |
| Hub | [`site/index.html`](site/index.html) |
| Vercel | [`vercel.json`](vercel.json) → `outputDirectory: site` |

## Local preview

```bash
python3 -m http.server 8765 --directory site
```

## Ship

```bash
cd special-projects/AmCham
git add site
git commit -m "Update AmCham site"
git push
```

Vercel: one project on `lauro-eio/amcham`, output = **`site`**.  
Do **not** publish into `global-leadership-preview` or `go2-view`.
