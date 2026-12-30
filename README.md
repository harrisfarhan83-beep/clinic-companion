# Clinic Companion

A web app for outpatient clinics, in Urdu and English. It helps doctors get a complete history before the visit, and checks that patients understand their illness and medicines before they go home.

**[Live demo →](https://harrisfarhan83-beep.github.io/clinic-companion/)** (best in Google Chrome; sign in with any 4 digits)

> Prototype with made-up data. It has not been used with real patients and does not give medical advice.

## The problem

Critical information is lost twice in a clinic visit: on its way to the doctor, when histories are rushed, and on its way home with the patient, who often leaves unsure of the diagnosis or how to take the medicines.

## What it does

**Before the doctor: Noor takes the history**
- Noor, an animated AI assistant, asks questions in Urdu or English. Patients can speak, type or tap.
- Patients check every answer before it is sent, and can ask for a person instead.
- Clear danger signs, such as blood in phlegm or breathlessness at rest, make Noor stop and tell the patient to call a nurse at once.

**For the doctor: an organised summary**
- Shows what to look at first, what is still missing, and what differs from the clinic file.
- The doctor reviews everything. Noor never diagnoses.

**Before going home: the understanding check**
- Noor explains the doctor-approved plan with pictures and voice, then asks questions about it.
- If an answer is wrong, she explains again. If it is wrong a second time, the care team screen shows that a nurse is needed.
- This is based on teach-back, an established way to check patient understanding.

**Also included:** waiting time, vitals, visit summary, medicines, costs, directions, and a chat for questions.

## Try it in two minutes

1. Open the demo, sign in, and tap **Talk to Noor**.
2. Answer a few questions, or tap **Demo shortcut: fill in sample answers**, then send them.
3. Tap **Demo shortcut: see what the doctor and nurse see**.
4. Go back and tap **Demo shortcut: jump to the end of the visit**, then **Check my plan**.

## How AI is used

The public demo runs **without** an AI connection. It uses fixed questions, keyword matching and the browser's speech recognition.

When an AI model is connected, it can also:
- understand a patient's story told in their own words
- ask up to two follow-up questions
- look for unusual danger signs in everything the patient has said
- compare the patient's own explanation with the doctor's plan
- draft the history for the doctor to edit and approve

### Two checks for danger signs

Danger signs often do not present in the usual way, so the app uses two checks:

- **Fixed rules** look for clear signs. They run in every version, with or without AI.
- **The AI** weighs the whole story, with the patient's age and the conditions on file, for less obvious signs such as new confusion.

The AI can raise an alert but never cancel one. If it is unsure, it leaves a note for staff without alarming the patient. It never names a diagnosis. If the AI fails, the fixed rules still run and the staff screen says that the AI check did not finish.

The AI check has only been tested with simulated replies so far. No system catches every danger sign, so staff should not rely on it alone.

## Safety and privacy

- All data is made up, and the app stores nothing. Refreshing the page clears it.
- If you use the microphone, your browser may send the audio to its own speech service. Please don't enter real health information.
- The questions, Urdu wording and treatment plan still need review by a clinician.
- Before any use with patients, the project needs ethics approval, patient consent, encrypted storage and secure staff logins.

## What's next

- A picture showing how the illness causes each symptom
- Daily medicine tracking that asks why a dose was missed
- Clinician and Urdu language review, then a small supervised pilot

## Running it locally

Download `index.html` and open it in Google Chrome. There is nothing to install. The microphone works more reliably on the live demo than from a local file.

## Credits

- Urdu voice generated with [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) (Apache 2.0)
- Urdu font: [Noto Nastaliq Urdu](https://fonts.google.com/noto/specimen/Noto+Nastaliq+Urdu) (SIL Open Font License)
