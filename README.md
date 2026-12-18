# Aviel Shaar

Computer Science student at Bar-Ilan University (Ilanot Honors Program, expected 2028). I build web apps end to end and small automation tools that keep running on their own.

I learn by shipping: each project below is something I planned, built, debugged and deployed myself. I use AI coding tools as part of the workflow, and I write the design and the reliability logic myself.

---

## Projects

### [Free-Natz](https://github.com/avielshaar/free-natz) · [live app](https://free-natz.surge.sh)

A map first PWA for Israeli drivers: does this road have a public transport lane (נת"צ) right now, and may I drive in it with my vehicle?

- 1,008 lane segments from the Ministry of Transport open dataset, with per day hours and allowed vehicle classes, so the same lane can be closed to a car and open to a taxi
- GPS matching that averages the last seconds of movement and drops lanes running across your direction of travel
- Offline support through a service worker, a time preview for any day and hour, route preview along lanes, and wrong lane reporting to a small backend
- No map library: the map is a canvas renderer over Esri raster tiles

`TypeScript` `React` `PWA` `Canvas` `Service Worker`

### [First Alert](https://github.com/avielshaar/first-alert)

Telegram to WhatsApp alert relay, running for a WhatsApp group of 60+ subscribers with about 5 seconds from the Telegram post to the message.

The problem it solves is reliability. One Telegram channel can be late, miss an alert, or get a detail wrong, so First Alert publishes only when two different channels report the same event, and each field (source, target area, ETA) needs its own two channel support. Hebrew rules classify first, Gemini only sees what the rules do not settle, and cursors, processor state and delivery retries survive restarts.

`Node.js` `GramJS` `whatsapp-web.js` `Gemini` `Jest` `Docker`

### [Amazon Clone](https://github.com/avielshaar/Amazon) · [live storefront](https://amazon-frontend-liard.vercel.app/)

MERN storefront: product grid and product pages from a REST API, a cart with stock checks, and JWT sign up and sign in. The React frontend and the Express API are deployed as two separate Vercel projects.

`React` `Vite` `Express` `MongoDB` `JWT`

### [Netflix Clone](https://github.com/avielshaar/Netflix) · [live app](https://netflix-frontend-weld.vercel.app/)

Netflix style streaming interface on the MERN stack, with its own catalog in MongoDB instead of an external API: 29 titles across 14 generated lists, hover trailer previews, full screen playback, search with genre and sort filters, and a personal list per user.

`React` `Vite` `Express` `MongoDB` `react-youtube`

---

## Also on GitHub

- **[psn-stock-bot](https://github.com/avielshaar/psn-stock-bot)**: Python bot that watches PlayStation gift card stock on Amazon.in and sends Telegram or WhatsApp alerts, with confirmation checks before alerting, saved state so a restart does not duplicate alerts, and a pytest suite over saved pages.
- **[over-powered](https://github.com/avielshaar/over-powered)**: Godot multiplayer arena prototype with a Node.js realtime server.

---

## Tech stack

| | |
| --- | --- |
| **Languages** | JavaScript · Python · C# |
| **Also studied** | C · C++ · Java |
| **Frontend** | React · Vite · React-Bootstrap · Canvas |
| **Backend** | Node.js · Express · REST |
| **Databases** | MongoDB · Mongoose · SQL |
| **Tools** | Git · GitHub · Docker · Jest · pytest · VS Code · Visual Studio |
| **AI tools** | Claude Code · Cursor · Gemini API |

---

## Education

B.Sc. Computer Science, Bar-Ilan University, Ilanot Honors Program. Expected graduation 2028.

---

## Connect

[LinkedIn](https://www.linkedin.com/in/avielshaar/) · [shaaraviel@gmail.com](mailto:shaaraviel@gmail.com)
