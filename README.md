Cloud Monitoring Dashboard

By Ubanya A · GitHub: Ubanya-24 · ubanyaanbarasu@gmail.com

A real-time monitoring dashboard built with Node.js and Express. It tracks server health (CPU, memory, disk, load, uptime) and website uptime and latency, shows live charts, and raises alerts when thresholds are crossed or a site goes down. It needs no database and no external services, so you can run it on any cloud VM (for example an AWS EC2 instance) or on your own laptop.

1. Project structure
text
cloud-monitoring-dashboard/
├── server.js             # Express API, schedulers, alert logic
├── lib/metrics.js        # host metrics (Node core modules only)
├── lib/util.js           # URL validation, uptime and latency helpers
├── public/               # dashboard (HTML, CSS, vanilla JS, canvas charts)
├── test/util.test.js     # unit tests (node:test)
├── data/                 # monitored websites are saved here
├── .env.example
└── package.json
2. Features
Live CPU and memory charts (last 10 minutes), disk usage, load average, uptime
Add and remove websites or API endpoints to monitor (up/down status, latency, uptime %, trend bars)
Alerts for high CPU, memory or disk usage, and for sites going down or recovering
Optional webhook notifications (Slack or Discord compatible)
Optional HTTP Basic authentication
Configurable intervals and thresholds through environment variables
Light and dark mode, responsive layout
3. Screenshots
<!-- After you take screenshots, save them in a screenshots/ folder, then remove the comment markers around the lines below. --> <!-- ![Dashboard](screenshots/dashboard.png) -->
4. Run locally

Requirements: Node.js 18.15 or newer.

bash
git clone https://github.com/Ubanya-24/cloud-monitoring-dashboard.git
cd cloud-monitoring-dashboard
npm install
cp .env.example .env     # optional, defaults work without it
npm start

Open http://localhost:3000. Run tests with npm test.

Note: environment variables in .env are not loaded automatically. Either export them in your shell (for example PORT=4000 CPU_ALERT=70 npm start) or run node --env-file=.env server.js on Node 20.6+.

5. Configuration
Variable	Default	Meaning
PORT	3000	HTTP port
METRICS_INTERVAL	5	Seconds between server metric samples
CHECK_INTERVAL	30	Seconds between website checks
CPU_ALERT, MEM_ALERT, DISK_ALERT	85, 90, 90	Alert thresholds in percent
ALERT_WEBHOOK_URL	none	Receives a JSON POST for each alert
APP_USER, APP_PASS	none	Enable HTTP Basic authentication
6. API reference
Method	Route	Purpose
GET	/api/health	Simple health check (used by the default monitor)
GET	/api/overview	Metrics, history, website statuses and alerts
POST	/api/targets	Add a website {name, url}
DELETE	/api/targets/:id	Remove a website
7. Security notes
The server makes outbound requests to the URLs you add. Only allow trusted people to use the dashboard, and set APP_USER and APP_PASS before exposing it to a network. Put it behind HTTPS (reverse proxy) in production.
Only http and https URLs without embedded credentials are accepted.
Metrics and alert history are kept in memory and reset on restart. Memory usage shown is total minus free memory, which on Linux includes cache.
8. Ideas to extend
Read AWS CloudWatch metrics (EC2, RDS, S3) with the AWS SDK
Persist history in SQLite or InfluxDB
Email or Telegram alerts
Monitor several servers by running an agent on each one
9. Project summary

Objective: Monitor server health and website availability in one dashboard.

Backend: Node.js, Express. Frontend: HTML, CSS, vanilla JavaScript (canvas charts). Tests: Node built-in test runner.

10. Author

Ubanya A · GitHub: Ubanya-24 · ubanyaanbarasu@gmail.com · LinkedIn: Ubanya Anbarasu

Licensed under the MIT License (see LICENSE).
