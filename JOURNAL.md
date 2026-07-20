# Journal

This file is my running record of progress throughout Module 3. A new section is added each week.

## Week 7 — Issue selection

**Issue link:** https://github.com/ascherj/pathreview/issues/68

**Issue title:** Add a safety event count to the health check endpoint

**Tier:** [x] Tier 1  [ ] Tier 2  [ ] Tier 3

**Problem summary:**
Right now the `/health` endpoint just tells you if the service is up — it doesn't say anything about
what the safety system is doing. If you want to know how many safety events fired recently, you have
to go dig through the monitoring dashboard instead of just hitting `/health`. This issue wants that
gap closed by adding a `safety_events_last_hour` count straight into the health check response, so
someone can see recent safety activity at a glance. I'll mostly be working in `api/routes/health.py`
and `safety/monitoring.py` — probably adding a method to the safety monitor that counts events in a
rolling one-hour window, then hooking that into the health response.

**Branch name:** fix/68-safety-event-count-health-check

**Setup confirmation:** [y] App runs locally at localhost:5173
