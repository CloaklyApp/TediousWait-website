# Tedious Wait Website

Official website for **Tedious Wait** — the waiting time tracker for iOS. *All must wait.*

This site provides the three URLs required for App Store submission:

| App Store Connect field | URL |
|---|---|
| Privacy Policy URL | `https://tediouswait.cloakly.ai/privacy.html` |
| Terms of Service (EULA) link | `https://tediouswait.cloakly.ai/privacy.html#terms` |
| Support URL (Technical Support) | `https://tediouswait.cloakly.ai/support.html` |
| Marketing URL (Homepage) | `https://tediouswait.cloakly.ai/` |

## 📁 Structure

```
tediouswait-website/
├── index.html          # Marketing homepage
├── support.html        # Support center & ticket submission
├── privacy.html        # Privacy policy & terms of service (#terms anchor)
├── css/
│   └── style.css       # Main stylesheet
├── assets/
│   └── logo.png        # Tedious Wait app icon (1024×1024)
├── CNAME               # tediouswait.cloakly.ai
└── DEPLOYMENT.md       # GitHub Pages / DNS setup guide
```

## 📄 Pages Overview

### Homepage (index.html)
- Hero with the "All must wait." slogan
- Feature grid: 20 scenes, boredom score, 89 badges, Wrapped & personality, posters, live card, privacy
- Scene cloud (all 20 wait scenes)
- Pricing: Free / Pro Yearly $14.99 (7-day trial) / Pro Lifetime $29.99, Monthly $1.99 in-app
- FAQ (8 questions covering location, data, purchases, manual entry)
- CTA sections

### Support Center (support.html)
- Ticket submission form with categories (bug / feature / billing / restore) and priorities
- Quick help cards (email, FAQ, restore purchases, delete data)
- Common issues: restore failures, badge rules, poster export, subscription cancellation, data deletion, interrupted timers

### Privacy Policy + Terms (privacy.html)
- Zero data collection commitment (no server, no account, no analytics, no location)
- Local-only storage guarantee, photo handling, GDPR/CCPA/PIPEDA compliance
- Terms of Service section (`#terms` anchor) with subscription auto-renewal disclosure — required by Apple Guideline 3.1.2 for apps with auto-renewable subscriptions

## 🎨 Design

Apple-style design language adapted to the Tedious Wait brand:
- Warm paper background (`#FFFDF8` / `#F7F3EA`), ink text (`#201D18`)
- Teal primary (`#0E8A8A`), amber accent (`#E8A13C`)
- SF Pro font stack, iOS-style cards, sticky blurred header
- Fully responsive (nav collapses to Download button on mobile)
- Zero tracking scripts, zero cookies, zero analytics

## 🚀 Deployment

Static site — deploy to GitHub Pages (see `DEPLOYMENT.md` for DNS setup), or drag-and-drop to Netlify / Cloudflare Pages / Vercel.

Local preview:
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## ✏️ Before Going Live

- [ ] Replace `https://apps.apple.com/app/tedious-wait` with the real App Store URL once published
- [ ] Verify DNS: `tediouswait.cloakly.ai` CNAME → GitHub Pages
- [ ] Enable GitHub Pages (Settings → Pages → main branch) and Enforce HTTPS
- [ ] Link the two policy URLs in App Store Connect (Privacy Policy URL + App Privacy — Answers "Data Not Collected")
- [ ] Add the same two URLs to the in-app Paywall footer (Apple 3.1.2)

## 📞 Support

- Email: cloaklyapp@gmail.com
- Ticket form: `support.html`

## 📄 License

© 2026 Tedious Wait. All rights reserved.
