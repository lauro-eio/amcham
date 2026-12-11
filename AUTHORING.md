# Authoring — AmCham

Policies: [`../POLICIES.md`](../POLICIES.md).

## Add an HTML engagement

1. Create workspace twin `{slug}/META.md` (channel `html` or `both`) and optional `{slug}/_work/`.
2. Put publishable pages under `site/{slug}/`.
3. Link from [`site/index.html`](site/index.html).
4. Document `egregor` / `local` siblings in [`README.md`](README.md) only — not on the hub.

## Add an Egregor-only engagement

1. Ship pack under `global-leadership/jobs/{client}/{code}-{tier}-{locale}/` (production) or `jobs/demo/{client}/` (one module).
2. List job-id + channel `egregor` in README — **not** on `site/index.html`.

## Workshop factory (discover → Egregor) — when applicable

POLICIES §6a. Factory `brief-a*` / `spine-lock` stay authoring. Client chrome = `brief-platform*`.

```bash
python3 ../scripts/gen_brief_platform.py AmCham --force
# from egregor-api-demo — Demo book (not GL-Catalog; not production Workshop book)
python scripts/upload_content.py -f ../special-projects/AmCham/briefs/{code} \
  --target-book DEMO_BOOK_UUID --preview
```

Sample module packs (e.g. M01 · T2) upload as separate units into the same Demo book.

## Do not

- Nest git remotes under this hub
- Put `_work/`, briefs, or scripts under `site/`
- List `egregor` or `local` on the Vercel hub
- Upload factory A* as default client chrome; mix Demo into the Workshop book
