# SE_MircoProject

# SKYGOD – Smart Weather Monitoring System
 
*See Beyond the Sky.*
 
**Live demo:** https://skygod.onrender.com/
 
> The demo runs on a free hosting plan. If nobody has visited for a while, the first load can take about a minute while the server wakes up.
 
---
 
## 1. Overview
 
SKYGOD is a weather monitoring dashboard built as a B.Tech Software Engineering project. It shows current conditions, forecasts and analytics for any city, generates weather alerts and recommendations, and changes its background and animation to match the weather (sunshine, clouds, fog, rain, thunderstorm, snow, clear night).
 
It has two parts:
 
| Part | Technology | Role |
|---|---|---|
| **Frontend** | HTML5, CSS3, vanilla JavaScript, Chart.js | The dashboard users see |
| **Backend** | Node.js, Express, SQLite | Accounts, saved cities and feedback API; also serves the frontend |
 
Weather data comes from the free **Open-Meteo** APIs (no API key needed).
 
## 2. Features
 
- **Dashboard:** current temperature, condition, feels-like, humidity, wind speed and direction, pressure, UV index, visibility, rain chance, sunrise and sunset, today's high and low, and a smart summary.
- **Live Monitor:** current readings with automatic refresh every 5 minutes.
- **Forecast:** next 24 hours and 7 days, with charts.
- **Analytics:** temperature, humidity, rainfall and weekly high/low charts (forecast data).
- **Alerts:** rule-based Low / Moderate / High alerts for heavy rain, heat, strong wind, high UV and thunderstorms. They are clearly labelled **demo alerts, not official government warnings**.
- **Recommendations:** umbrella, outdoor activity score, sun protection, hydration and travel advice.
- **Saved Cities:** add, remove and compare cities (stored in the browser's LocalStorage).
- **Search and location:** city search, browser geolocation, °C/°F toggle.
- **Weather effects:** animated sun, clouds, fog, rain with ripples and a water level, lightning, snow, and a night sky. A dropdown lets you preview each effect.
- **Responsive design:** desktop, tablet and mobile (hamburger menu on small screens).
- **Login / Register page:** a demo form with validation and a password visibility toggle.
- **About & Contact:** project information and a feedback form.
 
## 3. Project structure
 
```
skygod/
├── index.html  style.css  app.js     Frontend
├── server/
│   ├── index.js                      Express app: security headers, rate limits, static files, API routes
│   ├── db.js                         SQLite schema (users, locations, feedback)
│   ├── middleware.js                 JWT cookie authentication helpers
│   ├── validate.js                   Input validation
│   └── routes/
│       ├── auth.js                   Register, login, logout, current user
│       ├── locations.js              Saved cities
│       └── feedback.js               Feedback form
├── test/smoke.js                     End-to-end API tests (npm test)
├── package.json  package-lock.json
├── render.yaml                       Render deployment blueprint
├── .env.example  .gitignore
└── README.md
```
 
## 4. Run locally
 
1. Install **Node.js 22** (the project is pinned to 22.x).
2. In the project folder run:
```bash
npm install
npm start
```
3. Open **http://localhost:3000**.
4. Optional: copy `.env.example` to `.env` to set `PORT`, `JWT_SECRET` and `DB_PATH`.
 
The server serves the frontend and the API from the same address, so no extra setup is needed. You need an internet connection for the Open-Meteo APIs and the Chart.js CDN.
 
**Frontend only:** open the folder in VS Code and run `index.html` with the Live Server extension. The weather features work without the backend.
 
## 5. APIs used
 
**External (Open-Meteo):**
- Geocoding: `https://geocoding-api.open-meteo.com/v1/search`
- Forecast: `https://api.open-meteo.com/v1/forecast`
 
If these cannot be reached, the app shows clearly labelled sample data instead of live data.
 
**Own backend API** (base URL `/api`, JSON, login via httpOnly cookie `sg_token` valid for 7 days):
 
| Method | Endpoint | Login needed | Body | Success |
|---|---|---|---|---|
| GET | `/api/health` | no | – | 200 `{status:"ok"}` |
| POST | `/api/auth/register` | no | `name, email, password` | 201 `{user}` + cookie |
| POST | `/api/auth/login` | no | `email, password` | 200 `{user}` + cookie |
| POST | `/api/auth/logout` | no | – | 200 `{ok:true}` |
| GET | `/api/auth/me` | yes | – | 200 `{user}` |
| GET | `/api/locations` | yes | – | 200 `{locations:[…]}` |
| POST | `/api/locations` | yes | `name, country?, latitude, longitude` | 201 `{location}` |
| DELETE | `/api/locations/:id` | yes | – | 200 `{ok:true}` |
| POST | `/api/feedback` | optional | `name, email, message` | 201 `{ok:true}` |
 
Errors are returned as `{ "error": "message", "errors": { "field": "message" } }`. Common codes: 400 validation, 401 not logged in or wrong credentials, 404 not found, 409 duplicate email or city, 429 too many requests.
 
Try it with curl (`-c` and `-b` keep the login cookie):
```bash
curl -c jar.txt -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@example.com","password":"Passw0rd123"}' \
  http://localhost:3000/api/auth/register
curl -b jar.txt http://localhost:3000/api/auth/me
curl -b jar.txt -H "Content-Type: application/json" \
  -d '{"name":"Mumbai","country":"India","latitude":19.07,"longitude":72.88}' \
  http://localhost:3000/api/locations
```
 
## 6. Security
 
- Passwords are hashed with **bcrypt** (cost 12) and never stored or returned in plain text.
- Sessions use a **JWT in an httpOnly, SameSite=Lax cookie** (`Secure` in production), so JavaScript cannot read the token.
- Login gives the same error for an unknown email and a wrong password.
- All SQL uses **parameterised queries**, and every input is validated on the server.
- `helmet` security headers with a Content-Security-Policy, a request size limit, and **rate limiting** (stricter on login, register and feedback).
- Only `index.html`, `style.css` and `app.js` are public; server code and the database are not served.
- Users can only read and delete their own saved cities.
 
## 7. Testing
 
```bash
npm test
```
 
Runs 23 automated end-to-end checks against an in-memory database: registration and validation, duplicate handling, login and logout, session protection, saved cities (add, list, duplicate, delete), feedback, malformed input, and confirmation that server files are not exposed.
 
Manual checks worth demonstrating: search several cities, switch °C/°F, try the weather-effect dropdown, resize the browser to mobile width, and open every page from the menu.
 
## 8. Deploy to Render
 
1. Put the project on GitHub so that `package.json` is at the top level of the repository (or set **Root Directory** to the folder that contains it in Render's settings).
2. On https://render.com choose **New + → Web Service** and connect the repository.
3. Settings: **Runtime** Node, **Build Command** `npm install`, **Start Command** `npm start`, **Instance Type** Free.
4. Add environment variables:
   - `NODE_ENV` = `production`
   - `NODE_VERSION` = `22`
   - `JWT_SECRET` = a long random string, for example from `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`
5. Set **Health Check Path** to `/api/health` and create the service.
 
Alternatively choose **New + → Blueprint**; Render reads `render.yaml` (it must be at the repository root).
 
**Free-plan limits** (check Render's current pricing page): services sleep when idle, and the free filesystem is temporary, so the SQLite database is wiped on each restart or redeploy. Registered users, saved cities and feedback are therefore lost. To keep data, use a paid instance with a persistent disk and set `DB_PATH` to a path on that disk, or use a hosted database.
 
## 9. Software Engineering notes
 
- **Architecture:** three tiers (presentation in the browser, application logic in Express, data in SQLite), with the browser also calling the Open-Meteo service directly.
- **Process:** requirements, design, implementation, testing and deployment, as in the SDLC.
- **Design choices:** separation of concerns (routes, validation, middleware, database), reusable functions, and input validation at the boundary.
- **Suggested diagrams for the report:** use-case diagram (visitor, registered user), ER diagram (users, locations, feedback), sequence diagram for login, and a data-flow diagram for fetching weather.
 
## 10. Known limitations
 
- The frontend (`app.js`) does not call the backend API yet. Login, saved cities and the feedback form still use their built-in demo and LocalStorage behaviour. The API itself is complete and tested.
- The Login/Register page is a demo form; real authentication will work once the page is connected to the API.
- The map page is a placeholder; the Leaflet map is not built yet.
- Analytics uses forecast data only; observed history from the Open-Meteo Archive is not integrated yet.
- Alerts are demo rules, **not official government warnings**. Always follow your national weather service (for example IMD in India) in an emergency.
- No email verification or password reset.
