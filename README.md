# ✂️ Snip — URL Shortener & Analytics

Long URL → short Base62 code, custom alias, expiry, QR code aur click analytics
(clicks per day, referrer, device) — ek hi premium `index.html` me, bina backend ke.
Data browser ke `localStorage` me rehta hai.

> **Honest note:** Ye ek frontend simulation hai. Short domain (`snip.link`) asal me
> resolve nahi hota — "▶ Redirect" button wohi flow simulate karta hai jo real
> server karta: code lookup → click record → `302` redirect. Neeche wohi
> production design samjhaya hai jo is UI ke peeche hota hai.

## ✨ Features

- **Shorten** — long URL validate karke short code generate hota hai
- **Base62 codes** — auto-generated, collision-checked
- **Custom alias** — `snip.link/my-link` (3–30 chars, unique check ke saath)
- **Expiry** — 1 hour / 1 day / 7 days / 30 days / never; expired link pe `410 Gone` simulation, click record nahi hota
- **Redirect simulation** — click record hota hai (timestamp, referrer, device), phir destination khul sakta hai
- **My Links** — search, sort (newest / most clicks / oldest), per-link click counts, expiry badges, copy / QR / delete
- **Analytics** — Canvas bar chart (clicks per day, 7/14/30 days), referrer breakdown, device breakdown, recent clicks feed
- **QR codes** — [api.qrserver.com](https://api.qrserver.com) image API se, downloadable PNG
- **localStorage** — links + clicks persist; JSON export, demo-data restore, clear-all

## 🚀 Run it

Koi build step nahi hai:

```bash
# option 1: file seedha kholo
open index.html

# option 2: local server (recommended)
python3 -m http.server 8000
# → http://localhost:8000
```

Ya GitHub Pages: repo **Settings → Pages → Deploy from branch (`main`, `/`)**.

## 🧠 How a real URL shortener works

### 1. Base62 encoding

Short code ek number ko Base62 me likhna hai — alphabet
`0-9 a-z A-Z` = 62 characters, URL-safe, koi special char nahi.

```
ID 100000  →  100000 ÷ 62 …  →  "4c92"
6-char code → 62⁶ ≈ 56.8 billion unique links
7-char code → 62⁷ ≈ 3.5 trillion
```

Do common strategies:

| Strategy | Kaise | Trade-off |
|---|---|---|
| **Counter + Base62** | DB auto-increment ID encode karo | Predictable codes (`4c92`, `4c93`…), enumeration easy |
| **Random / hash** | Random 6–7 chars ya URL ka hash, collision pe retry | Unpredictable, lekin uniqueness check zaroori |

Is project me timestamp + random ko Base62-encode karke existing codes se
collision check hota hai; custom alias bhi usi namespace me unique rehta hai.

### 2. Redirect: 301 vs 302

```
GET /4c92
→ lookup code → long URL
→ record click (time, Referer header, User-Agent → device)
→ HTTP 302 Found
  Location: https://example.com/very/long/path
```

- **301 Moved Permanently** — browser cache kar leta hai; agli baar server tak
  request aati hi nahi, toh **clicks count nahi hote** aur destination badal
  bhi nahi sakte.
- **302 Found (temporary)** — har visit server se guzarta hai, isliye analytics,
  expiry aur link-editing kaam karte hain. Shorteners isiliye 302 (ya 307) use karte hain.
- **Expired / deleted link** → `410 Gone` (permanently gone) ya `404`.

### 3. Database & index notes

```sql
CREATE TABLE links (
  id         BIGINT PRIMARY KEY AUTO_INCREMENT,  -- Base62 source
  code       VARCHAR(30) NOT NULL,
  long_url   TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP NULL
);
CREATE UNIQUE INDEX idx_links_code ON links(code);  -- ← sabse important

CREATE TABLE clicks (
  id       BIGINT PRIMARY KEY AUTO_INCREMENT,
  link_id  BIGINT NOT NULL,
  clicked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  referrer VARCHAR(255),
  device   VARCHAR(32),
  INDEX idx_clicks_link_time (link_id, clicked_at)  -- analytics queries ke liye
);
```

- Redirect path **read-heavy** hai (likhne se kahin zyada padha jata hai).
  `code` pe **unique index** lookup ko O(log n) rakhta hai aur duplicate
  alias ko DB level pe rokta hai — sirf app-level check race condition me fail hota hai.
- Hot links ke liye **cache** (Redis: `code → long_url`, TTL = expiry tak)
  DB ko redirect traffic se bachata hai.
- Clicks alag table me append-only rakho; "clicks per day" jaisi queries
  `(link_id, clicked_at)` composite index se fast hoti hain. Bahut bade scale
  pe clicks ko queue (Kafka) se async likhte hain taaki redirect slow na ho.
- Expiry check redirect ke time hota hai; purane rows background job se saaf
  hote hain (lazy + scheduled cleanup).

### 4. Analytics data kahan se aata hai?

| Field | Source |
|---|---|
| Timestamp | Server clock jab redirect request aayi |
| Referrer | `Referer` HTTP header (Direct = header absent) |
| Device / browser | `User-Agent` header parse karke |
| Country (production) | IP → GeoIP database lookup |

Is demo me device asal `navigator.userAgent` se aata hai aur referrer
simulate hota hai, kyunki bina server ke `Referer` header milta hi nahi.

## 🗂 Project structure

```
url-shortener-analytics/
├── index.html   # poora app — UI + Base62 + analytics chart + localStorage
└── README.md
```

## 🔮 Production me kya add hoga

- Backend API (`POST /api/links`, `GET /:code` → 302) + real domain
- Auth + per-user links, rate limiting, spam/abuse checks (malicious URL scan)
- Redis cache, click queue, GeoIP country analytics
- Link editing, password-protected links, UTM builder

## 👤 Author

**Vansh Kesar** — B.Tech AI @ SRMIST · [GitHub](https://github.com/vanshkesar23)
