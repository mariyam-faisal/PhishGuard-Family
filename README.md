# PhishGuard-Family

**A multilingual scam checker that helps non-technical families spot suspicious texts and emails.**

> 🏆 **Winner: Best Open-Source AI Project** at the ElleHacks x Hacktoberfest Hack Day (October 2026)

## Overview

PhishGuard-Family is a scam checker our team built at the ElleHacks x Hacktoberfest Hack Day. A user pastes a suspicious text or email (or uploads a screenshot) and picks a language. The app then gives a clear verdict, explains the warning signs in simple words, and tells the user what to do next.

We designed it for non-technical people, especially immigrant families, who find it hard to tell real messages from scams such as fake CRA, Canada Post, bank and job messages.

We combined rule-based scam checks with a small open-weight language model (Gemma 3 4B) that runs on the user's own computer through Ollama.

## Hackathon Entry

This project was built by a team of four at the **ElleHacks x Hacktoberfest Hack Day** (October 2026), where it won **Best Open-Source AI Project**.

- **Challenge:** Best Open-Source AI Project
- **Built on:** Gemma 3 4B, Ollama
- **License:** MIT

## Motivation

We built this project because scam messages pretending to be the CRA, Canada Post, banks or employers are hard to spot, especially for people who are new to the country, not confident with technology, or reading in a second language. We wanted a tool that explains, in plain words and in the user's own language, what looks wrong with a message and what to do next.

## Languages

- English
- Urdu (اردو)
- Spanish (Español)
- Arabic (العربية)
- Hindi (हिन्दी)
- French (Français)

## Features

- **Clear verdict:** Scam, Suspicious or Looks safe, shown with a colour, an icon and a word (never colour alone)
- **Highlighted message:** the suspicious phrases are highlighted inside the message that was pasted
- **Red flags and advice:** the warning signs, in simple words
- **What to do now:** fixed, never AI-generated steps, such as forwarding scam texts to 7726 and reporting to the Canadian Anti-Fraud Centre
- **Warn my family:** a short shareable warning with a copy button. It never includes names, phone numbers, emails or links from the original message
- **Screenshot upload:** the model reads the text from a screenshot, then checks it
- **Example messages:** one-click examples (a fake package fee, a fake CRA message and a normal school reminder)
- **Help pasting:** a short "Need help pasting a message?" guide in all six languages
- **Accessibility:** a "Make text bigger" switch, right-to-left layout for Urdu and Arabic, the Lexend font (designed for easier reading) and a Read aloud button that uses the browser's voice
- **Privacy:** the message is checked on the user's computer, and a status light shows whether the AI is running

## How It Works

```
Message --> rules.py --> Gemma 3 4B via Ollama --> checker.py --> app.py
            instant      explains in the user's    merges the     shows the
            checks       language, using the       results        result
                         rule findings as evidence
```

1. **The user pastes a suspicious message** and picks a language.
2. **Rule checks run first** (`rules.py`). They catch known scam patterns for certain: gift card or crypto payments, threats of arrest, requests for a PIN or SIN, short links, lookalike links pretending to be CRA, Canada Post or a bank, and urgency. Some keywords are checked in several languages.
3. **The AI model explains** (`checker.py`, `prompts.py`). The rule findings are passed to Gemma as evidence. It returns a verdict, red flags, advice, exact phrases to highlight and a short family warning in the chosen language.
4. **The results are merged.** The rules can raise a verdict but never lower it, so the small model can't call a scam "safe". Highlights are kept only if they really appear in the message. If the model is not running, the app still shows the rule checks and never calls a message "Safe" without the AI.
5. **The family warning is cleaned.** Links, phone numbers and emails are removed, so it is safe to share.
6. **Fixed next steps are shown** in the chosen language (`resources.py`), so the phone numbers are always correct.
7. **The app shows the result** (`app.py`) using Streamlit. All model output is HTML-escaped before it is displayed.

## Technology / Tools Used

| Tool | What it is used for |
|---|---|
| Python | The main language of the project |
| Streamlit | The web interface (Apache-2.0) |
| Ollama | Runs the language model on the user's computer |
| Gemma 3 4B (`gemma3:4b`) | The open-weight small language model by Google, under the [Gemma Terms of Use](https://ai.google.dev/gemma/terms) |
| ollama-python | Connects the app to the local model (MIT) |
| Google Fonts | Lexend and open fonts for Urdu, Arabic and Hindi text (SIL Open Font License). The page loads these from the internet, so without a connection it falls back to the computer's default fonts |

## Project Files

```
PhishGuard-Family/
├── README.md
├── LICENSE
├── .gitignore
└── app/
    ├── app.py
    ├── checker.py
    ├── rules.py
    ├── prompts.py
    ├── resources.py
    ├── config.toml
    ├── requirements.txt
    ├── run_tests.py
    ├── test_messages.json
    ├── results.md
    ├── phishguard-icon.png
    ├── phishguard-mascot.png
    └── (auto-generated .pyc files)
```

| File | What it does |
|---|---|
| `app/app.py` | The Streamlit app people see |
| `app/checker.py` | Runs the rules, asks the model and merges the results |
| `app/rules.py` | Scam rule checks that run before the AI |
| `app/prompts.py` | The instructions given to the model, in six languages |
| `app/resources.py` | Fixed "what to do" steps and privacy note in every language |
| `app/config.toml` | Streamlit settings |
| `app/requirements.txt` | The Python packages the project needs |
| `app/run_tests.py` | Runs the test messages through the checker |
| `app/test_messages.json` | The test messages |
| `app/results.md` | The test results |
| `app/phishguard-icon.png`, `app/phishguard-mascot.png` | The logo and mascot images |
| `LICENSE` | MIT license |

## How to Run It

You need Python 3.9 or newer and [Ollama](https://ollama.com/).

1. Install Ollama and open it (it must stay running).
2. Download the model:
   ```
   ollama pull gemma3:4b
   ```
3. Get the code and go into the project folder:
   ```
   git clone https://github.com/mariyam-faisal/PhishGuard-Family.git
   cd PhishGuard-Family/app
   ```
4. Install the packages:
   ```
   pip install -r requirements.txt
   ```
5. Start the app:
   ```
   streamlit run app.py
   ```
6. Open http://localhost:8501 in your browser.

## Screenshots

<img width="730" height="431" alt="1" src="https://github.com/user-attachments/assets/d63eb693-0345-4e96-b109-dbf14e43ebc1" />
<img width="734" height="428" alt="2" src="https://github.com/user-attachments/assets/aa02cc9a-3085-4b28-b55e-b8c1286025b1" />
<img width="733" height="431" alt="3" src="https://github.com/user-attachments/assets/2f2cf363-87a6-4cc7-9b4b-803cad246e22" />
<img width="733" height="428" alt="4" src="https://github.com/user-attachments/assets/d188c7a7-b367-4c37-9cce-df3101cc119e" />
<img width="736" height="428" alt="5" src="https://github.com/user-attachments/assets/9501f9e0-8ca8-4e16-ad8e-421806df1962" />

## Limitations

- It's a helper, not a guarantee. The app tells users to confirm with the real organization through its official website or phone number.
- A small model can make mistakes on unusual messages. The rule checks reduce that risk but don't remove it.
- It only reads the text. It doesn't open links or check websites.
- A check can take around 20 seconds, especially the first one, while the model loads.
- Read-aloud voices depend on the voices installed on the computer.

## Team

PhishGuard-Family was built together by our team of four. We worked on every part of the project as a team: the prompts, the scam rules, the code that merges the rules with the AI, the multi-language support and the app.

- Areej Tariq
- Basmah Khalid
- Hibbah Owais
- Mariyam Faisal

## License

MIT. See the [LICENSE](LICENSE) file.

## Disclaimer

This is a helper, not a guarantee. When in doubt, contact the organization using its official website or phone number.

