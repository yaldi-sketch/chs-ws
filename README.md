# chs-ws

Static marketing site for **Circular Healthcare Solutions** — healthcare waste software (WAD), materials research, and contact.

## Custom domain (GitHub Pages + 123reg)

This repo’s **`CNAME`** file is set to **`www.circularhealthcaresolutions.co.uk`**. Use that exact hostname in GitHub Pages (below) unless you deliberately choose a different subdomain.

### 1. GitHub (browser)

1. Open **https://github.com/yaldi-sketch/chs-ws** → **Settings** → **Pages**.
2. **Source**: **Deploy from a branch** → **Branch** `main`, folder **`/ (root)`** → Save.
3. **Custom domain**: `www.circularhealthcaresolutions.co.uk` → **Save** (must match `CNAME` in the repo).
4. After DNS propagates, enable **Enforce HTTPS**.

### 2. 123reg DNS

In **Advanced DNS** / **Manage DNS** for **`circularhealthcaresolutions.co.uk`**:

#### Recommended: site on **www**

| Type | Name / Host | Value / Points to | TTL |
|------|-------------|-------------------|-----|
| **CNAME** | **www** | **yaldi-sketch.github.io** | 3600 (or default) |

- Value must be exactly **`yaldi-sketch.github.io`** — no `https://`, no path.

#### Optional: apex **circularhealthcaresolutions.co.uk** (no `www`)

Add **four** **A** records for **`@`** (or blank host, depending on 123reg):

| Type | Name / Host | Value |
|------|-------------|--------|
| **A** | **@** | **185.199.108.153** |
| **A** | **@** | **185.199.109.153** |
| **A** | **@** | **185.199.110.153** |
| **A** | **@** | **185.199.111.153** |

Or use 123reg **web forwarding** from apex → `https://www.circularhealthcaresolutions.co.uk` if you prefer only `www` in GitHub.

### 3. Check DNS

`nslookup www.circularhealthcaresolutions.co.uk` — when ready, the answer should include **`yaldi-sketch.github.io`**.

---

Official GitHub apex IP list (if it changes):  
https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain
