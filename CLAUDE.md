# Travian Resource Manager: working rules

Two single-file web apps for a Thai Travian player (server ts21.x2.asia.travian.com, Gauls, no governors on this server).
- `index.html` = Travian Resource Manager (main app)
  - Since v2.47.0 rarely used parts live in `data/` and load on demand: `data/help.js` (CHANGELOG, CHANGELOG_EN, helpData(), HELP_META) · `data/i18n.js` (I18N English texts) · `data/oadata.js` (oasis reader data).
- `scout/index.html` = Travian Scout
- Live: GitHub Pages from branch `main` (push directly, no PRs).

## Talking with the user
- Reply in Thai.
- Ask before building when there are choices. Short option buttons, recommended option first.
- Show a preview (screenshot) before any UI change.
- "ทำทีละอัน ลิสมาก่อน" = list first, then do one at a time.
- If the user says stop / let's talk first, stop and discuss.
- Report in Thai at the end: what changed, what was tested, what was not. Delete test screenshots afterwards.

## Never
- Never build or suggest extensions, userscripts, bookmarklets or anything that automates or reads the Travian game page (Travian forbids it; the TRM Bridge extension was removed in v1.60). Copy-paste by the user and opening game links is fine.
- Do not test against the real Travian site or the real Firebase.
- Do not copy GetterTools' own sound.
- Never put a push token in the repo.

## Version bump (3 places)
- `<title>Travian Resource Manager vX`
- `cursor:pointer">vX<`
- `const APP_VERSION='X'`

## Change Log (in `data/help.js`)
- Entry: `[ver, main TH text, '.1–.N', TH summary, EN summary]`.
- New x.y.0: insert at index 0 as `["x.y.0", th, "", "", ""]` and add `CHANGELOG_EN['x.y.0']`.
- Patch (e.g. .4 → .5): **rewrite the whole summary of x.y.0–.N again every time**, never just append a line. Put the new 3–5 bullets in `e[1]` and `CHANGELOG_EN['x.y.0']`, set `e[2]=".1–.N"`, and leave `e[3]`/`e[4]` empty: `arr[0]=[newver, newTH, ".1–.N", "", ""]`.
- Edit with Python `json.loads` / `json.dumps(ensure_ascii=False)`. No raw `"` inside strings.
- **Summary format (always):** short bullets, 3–5 per version, one line each, about what the user can do, not how it was built. Lines start with `• ` and an emoji, joined with `\n`. Example:
  ```
  • 🏚️ บอกจำนวนโกดัง/ยุ้งที่ต้องมี ตอนอัปทุ่งแร่
  • 🏰 โดนตี: อ่านชื่อเมืองไม่ชัด → แตะเลือกจากรายการ
  • 🔎 โดนตี: เดาเผ่าคนตีจากไอคอนทหาร
  ```

## In-app manual (TH + EN), update with every feature (in `data/help.js`)
- Content: `helpData()` entries `['h-key',L(title),L(\`<ul>…</ul>\`,\`<ul>…</ul>\`)],`.
  - Add a `<li><b>Title</b>: text · text</li>` before the last `</ul>` of the TH part and of the EN part. Each bold-led `<li>` becomes one folded "details" item; ` · ` splits it into sub-bullets.
- Short page parts: `HELP_META[key]` = `{c: category, s: [th,en] subtitle, w: [th,en] what-for, st: [[th,en]…] 3 steps, tp: [[th,en]…] tips}`.
- Categories `HELP_CATS`: start · town · tool · data · help (follow the app menu).
- Layout: phone = category buttons → topic page with floating "‹ กลับคู่มือ"; PC (≥900px) = topic list left, content right.

## Checks before push
- Syntax (also run `new Function` on each `data/*.js`): `node -e "const s=require('fs').readFileSync('index.html','utf8');[...s.matchAll(/<script>([\s\S]*?)<\/script>/g)].forEach((x,i)=>{try{new Function(x[1])}catch(e){console.log(i,e.message)}})"`
- Playwright: set `localStorage 'trm-welcome'='done'`; phone viewport 390×844 and PC.

## Code pitfalls
- `T(id)` is the global town lookup, not a translator. Use `LN(th,en)` in helpers.
- Use `/* */` comments mid-line, never `//`.
- Nested ternaries inside template literals break easily.
- Theme vars: `--mute --panel --row --line --ink --accent --accent2 --good --warn`.
- Phone tables turn into cards unless the table has class `nomob`.
- Do not use the `aside` tag for new UI (the app styles `aside` as the town sidebar).
