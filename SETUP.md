# NeuroVitals dashboard and caregiver alerts

```
Glove (ESP32) --Bluetooth--> Dashboard page (Chrome on phone or laptop) --internet--> ntfy --> caregiver's phone
```

- The **dashboard** connects straight to the glove over Bluetooth. It shows the live state (rest / activity / stress), model confidence, heart rate, skin conductance, charts, a state timeline, a session summary and an event log.
- When the glove sends `"alert":1`, the dashboard:
  - shows a red banner, beeps and vibrates
  - shows a phone notification
  - sends a **push notification to the caregiver's phone** through ntfy, with the time, heart rate and a Google Maps link to the location
- If nobody taps **"I'm OK / Handled"** within 2 minutes, the alert also goes to a backup contact, if you set one.
- The firmware needs no changes.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole dashboard (no external libraries) |
| `sw.js` | Service worker, needed for notifications on Android, and lets the page open offline |
| `manifest.json`, `icon-*.png` | Let you "Add to Home screen" so it opens like an app |

## 1. Host the page (free, about 5 minutes)
Web Bluetooth only works on **https** pages (or `localhost`), so put the folder on GitHub Pages:
1. On github.com, create a new **public** repository, e.g. `neurovitals-dashboard`.
2. **Add file → Upload files**, drag in all 5 files and commit.
3. Go to **Settings → Pages**. Under "Branch", choose `main` and `/ (root)`, then **Save**.
4. After a minute your dashboard is live at `https://<your-username>.github.io/neurovitals-dashboard/`.

**Laptop only, no GitHub:** in this folder run `python -m http.server 8000`, then open `http://localhost:8000` in Chrome.

## 2. Use it on the wearer's phone (or a laptop)
1. Open the link in **Chrome on Android**, or **Chrome / Edge on a laptop**. iPhone browsers can't use Web Bluetooth, but an iPhone can still be the *caregiver* phone.
2. Optional: Chrome menu → **Add to Home screen**.
3. Turn on the glove, tap **Connect to glove** and pick **NeuroVitals**. Turn on phone Bluetooth and Location first, because Android needs both for Bluetooth scanning.
4. Tap **Allow phone notifications** and allow location when asked.
5. Keep the page open. It keeps the screen awake while connected.

## 3. Set up the caregiver
1. The caregiver installs the free **ntfy** app (Play Store / App Store).
2. On the dashboard, under **Alert settings**, enter the wearer's name and a **topic name**. Make it long and hard to guess, e.g. `neurovitals-ravi-7f3k9q`, because anyone who knows the topic can read the alerts. Then tap **Save settings**.
3. In the ntfy app, the caregiver taps **+** and subscribes to the **same topic name**.
4. Tap **Send test alert**. The caregiver's phone should ring within a few seconds.
5. Optional: put a second person's topic in **Backup contact**.

## Other features
- **Recalibrate:** sends `CAL` to the glove. The wearer then sits still for 3 minutes.
- **Download session CSV:** every 15 s window with its time, state, probabilities, HR, EDA and alert flag. Use it for your report, or to label your own sessions for retraining.
- **Demo mode:** a scripted story (calibrate → rest → walk → rest → stress episode → alert) for presentations or the Open House when the glove isn't connected. It's clearly marked "DEMO: simulated data".

## Limitations
- The wearer's phone must stay near the glove, with the page open and internet on. If the phone is locked for a long time, Android may pause the page. The screen wake-lock helps.
- ntfy.sh is a free public service and isn't meant for medical emergencies. For a real product, use your own ntfy server or a proper messaging service.
- Alerts come from a model that was about 77% accurate on unseen people, and it hasn't been tested on the target users. Treat an alert as "check in on them", not as a diagnosis.

## Tested
In headless Chrome, at phone and laptop sizes, using demo mode: charts, timeline, summary, alert banner, ntfy push (title, message and map link) and the "handled" follow-up all worked with no console errors. Bluetooth itself can only be tested with the real glove.
