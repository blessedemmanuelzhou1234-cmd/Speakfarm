# 🌾 SpeakFarm

**Speak a request. Get nearby help.** SpeakFarm is a voice-first platform that connects Indian farmers who need urgent field help with free helpers nearby: daily-wage workers, tractor and sprayer operators, and pump mechanics.

A farmer says, in their own language:

> *"Naalaikku kaalaiyila 7 manikku 3 aal venum, kalai edukka, oru aalukku 500 rooba"*
> ("Need 3 workers tomorrow at 7 AM for weeding, ₹500 per person")

SpeakFarm extracts the task, count, time, place and wage, reads it back for confirmation, alerts matching helpers, and returns confirmed names with Call and WhatsApp buttons.

> **Status:** working front-end prototype. Helpers are mock data and no real calls or messages are sent.

## The problem

Small and marginal farmers lose hours phoning contacts or waiting at village junctions when labour or a repair is needed at a time-critical stage (transplanting, weeding, spraying, irrigation repair, harvest). Capable workers nearby sit idle because nobody knew they were free. Typing on a small screen is impractical with wet or dirty hands, and many users are more comfortable speaking in their own dialect than reading English menus.

## What the prototype does

- **Two roles** via a top-bar switch: *I Need Help* (farmer) and *I Am Free* (helper).
- **Five-step voice flow:** listen → transcribe and extract → confirm by voice and card → match and dispatch → live acceptance and handoff.
- **Voice in and out:** Web Speech API for recognition and speech synthesis for spoken replies, with fallback to a simulated request, the sample dropdown, or typed input.
- **Code-mixed normalizer:** maps Tanglish and Hinglish terms (aal/mazdoor → worker, kalai → weeding, sinchai/thanni → irrigation, naalaikku/kal → tomorrow, rooba/rupaye → ₹, mani/baje → o'clock) and Tamil/Hindi number words before extraction.
- **Noise guardrail:** any field with confidence below 70% turns amber and triggers a single yes/no or re-say question. It never guesses.
- **One-tap correction:** tap one chip (for example "7:00 AM" or "₹500") and re-speak only that detail.
- **Missing-info prompts:** the assistant asks only for what was not said.
- **Matching engine:** filters six mock helpers around Arasur/Coimbatore by skill, availability (today/tomorrow) and distance (under 6 km), alerts the nearest, and fills the job as helpers accept.
- **Helper view:** toggle *Free Today / Free Tomorrow*, receive requests, and accept or decline.

## Run it

No build step and no dependencies. It is one HTML file.

```bash
git clone https://github.com/<your-username>/speakfarm.git
cd speakfarm
python3 -m http.server 8000
# open http://localhost:8000 in Chrome
```

Use **Chrome (Android or desktop)** for live speech recognition. Microphone access needs `https://` or `localhost`. Other browsers fall back to the simulated and typed inputs.

## Deploy free on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under *Build and deployment*, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your app will be live at `https://<your-username>.github.io/speakfarm/` within a minute or two.

## Try these sample requests

| Sample | What it shows |
|---|---|
| Tanglish: weeding (clear) | full extraction and confirmation |
| Tanglish: missing time and wage | the assistant asks only for what is missing |
| English: urgent borewell | technician matching within hours |
| Hinglish: irrigation | Hindi term normalization |
| Noisy: wind | amber low-confidence fields and the retry question |

To test both sides, make a request as a farmer, then switch to *I Am Free* and accept the job as the selected helper.

## Project structure

```
index.html     the whole app (HTML, CSS, JS)
docs/          product notes and pilot plan
README.md
LICENSE        MIT
```

## How the code is organised (inside `index.html`)

| Part | Role |
|---|---|
| `norm()` / `RX` / `NW` | code-mixed dictionary and number-word normalizer |
| `parse()` | extracts task, count, time, location and rate from normalized text |
| `decide()` | chooses the next step: ask, clarify, low-confidence check or confirm |
| `dispatch()` / `tick()` / `accept()` | matching and simulated live acceptance |
| `LN` | assistant lines in Tanglish and English |
| `render()` / `renderH()` | farmer and helper screens |

## Roadmap

- Replace mock helpers with a real database and helper onboarding by voice or WhatsApp
- Real outbound voice calls and WhatsApp audio (telephony and WhatsApp Business APIs)
- A server-side speech model with strong Tamil, Hindi, Telugu and Kannada dialect support
- Verification and trust: village references, completion history, no-show handling
- A check-in call before each job and automatic backup re-matching
- Separate flows for equipment and technician requests (diagnosis, parts, booking windows)

## Success metrics

- Median time from request to confirmed helper
- Share of requests filled within two hours
- Show-up rate on the day, after backup re-matching
- Repeat requests per farmer per crop season, without subsidies
- Share of requests completed entirely by voice

## Limitations

- Speech recognition quality depends on the browser and device.
- Extraction is rule-based and covers a limited vocabulary.
- Telugu and Kannada are not yet in the normalizer.
- All helpers, ratings and phone numbers are fictional.

## License

MIT. See [LICENSE](LICENSE).
