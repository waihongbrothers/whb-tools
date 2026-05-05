# Wai Hong Brothers — Internal Tools Hub

Single landing page that lists all internal tools used at Wai Hong Brothers Sdn Bhd. Each tool is hosted in its own repository; this hub only links to them.

## 🔗 Live URL

**`https://waihongbrothers.github.io/whb-tools/`**

(Future Phase 2: `https://tools.waihongbrothers.com/` once Cloudflare Access is enabled.)

---

## Currently Listed

| Tool | Repo | Sensitivity |
|------|------|-------------|
| Site Photo Tool | `whb-site-photo-tool` | 🟡 Internal |
| Watermark Tool | `watermark-tool` | 🟡 Internal |

## Coming Soon

- 💰 Material Price Masterlist (🔴 Confidential)
- 📊 Project Costing Calculator (🔴 Confidential)

---

## Adding a New Tool

When a new tool ships, add a card to `index.html`:

1. Open `index.html` on GitHub web → ✏️ Edit
2. Find the `<!-- ============ LIVE TOOLS ============ -->` block
3. Copy an existing `<a class="tool-card">…</a>` block and update:
   - `href` → live URL of the new tool
   - Icon (emoji)
   - English & Chinese name + description
   - `<span class="badge …">` → choose `open` / `internal` / `confidential`
4. Commit. GitHub Pages publishes the update within 1–2 minutes.

To remove a tool: delete that card block.

---

## Phase 2 — Access Control (Planned)

Once tools handle sensitive data (material prices, project costing, HR, finance), this hub and the protected tools will move behind **Cloudflare Access** with email-allowlist authentication on the custom domain `tools.waihongbrothers.com`.

Per-tool allowlists will be configured to keep total active users ≤ 50 (free Cloudflare Zero Trust tier) for as long as possible.

---

*Maintained by COO Office. Issues / requests → message Lychee.*
