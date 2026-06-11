It is a repo for storing model for converting speech to text.

Chant-Along
Status & Technical Overview
Anaadi iGurukulam · prepared for review · June 2026
1. What it is
Chant-Along lets a learner recite a Sanskrit śloka and get instant, teacher-like feedback. The app listens to the recitation, transcribes it, scores the pronunciation on four classical dimensions, and highlights exactly which syllables to correct. It runs in the web browser today and is built to also work in the mobile app — including fully offline.
2. How it works (end to end)
1.	The learner sees the verse and can listen to the teacher, with the text highlighting along as it plays.
2.	The learner records their recitation.
3.	Speech → text: the recording is converted to Devanāgarī — either on our server (full model, more accurate) or on-device in the browser (compact model, offline).
4.	Scoring (always on the device): the transcription is compared with the teacher reference and graded on four dimensions, plus an overall score.
5.	Feedback: it shows what was heard, highlights the exact wrong syllables, gives a per-dimension breakdown, and offers guidance.
The four scoring dimensions:
•	Varṇa — consonant accuracy
•	Mātrā — vowel length (short vs. long)
•	Sandhi — correct sound at word junctions
•	Saṃhitā — continuous, unbroken flow
Two practice modes are available: a part-by-part practice view, and a guided “smart touchless” trainer that coaches like a teacher — master each line, then combine two, then the half, then the whole, repeating each stage automatically until the learner scores ≥ 92%.
3. The recognition model
What we use, and why
•	Model: IndicConformer (Sanskrit) from AI4Bharat — the open, Indian-ecosystem (Bhashini / IIT-Madras) speech model. ~120M parameters.
•	“Acoustic-truth” (CTC) decoding — we read the audio without a language model, so the output reflects what was actually pronounced, including mistakes. A normal dictation system auto-corrects errors into the expected verse and hides them; that is the opposite of what a pronunciation coach needs.
•	Open & Sanskrit-capable — no per-use licensing or vendor lock-in.
•	Runs on the device — exportable to run in the browser and on phones, which makes the offline mode possible. One model serves web and mobile.
Same model as the existing (“legacy”) system
The legacy chant-along system uses the same model and the same method — AI4Bharat IndicConformer with the CTC decoder, plus a Levenshtein-based comparison producing the same four scores. In other words, we have rebuilt the proven legacy design (and extended it with on-device support, a richer UI, and the guided trainer). There is no separate, more-accurate model; the accuracy differences discussed in §5 come from *how the model is run*, not from a better model.
From a 500 MB research model to a 140 MB on-device component
•	The published model is a ~500 MB research artifact that only runs on Linux servers with heavy ML frameworks — unusable directly in a browser or phone.
•	We converted it to ONNX (an open, portable model format) so it can run with a lightweight runtime in the browser and on mobile.
•	We then compressed it with int8 quantization — storing each internal number in 8 bits instead of 32. Result: ~140 MB (≈ 3.5× smaller) for the on-device build, with a small accuracy cost (see §5).
Note: the server path can run the full-precision model (no compression), exactly as the legacy system does.
4. Key technology, briefly
•	Acoustic-truth transcription (CTC). Greedy decoding with no language model → the output is what was actually said, errors included. (The legacy design reached the same conclusion, rejecting Whisper/Gemini and forced-alignment for “hiding the acoustic truth.”)
•	ONNX. An open, universal model file format — like “PDF for documents, MP3 for music” — that lets a model trained in one framework run anywhere, including in the browser.
•	Quantization. Storing model numbers in 8-bit instead of 32-bit. Example: a weight of 0.7341892 is rounded to the nearest of 256 levels (≈ 0.7344) and stored as a 1-byte integer. What is lost is precision (the trailing decimals); across millions of weights this slightly shifts the output — a small accuracy trade for a much smaller, device-runnable model.
5. Accuracy — same model, different setups
All rows below are the same IndicConformer-CTC model and the same scoring. The differences come from precision and the audio front-end, not from a different model. Lower Character-Error-Rate (CER) is better.
Setup (all the same model + decoder)	CER*
Full precision, native front-end — server (legacy approach)	~9–14%
Our ONNX, full precision, corrected front-end	14.5%
Our ONNX int8 (140 MB) — on-device	16.5%
*Measured on a very small 2-clip set, so the numbers carry wide error bars — the legacy “full precision native” path measured between ~8.5% and ~13.8% across runs; treat ~9–14% as the band, not a precise figure. The legacy design document itself states no accuracy number. A larger evaluation set is the next step to firm these up.
What the gap is — and that it is closable:
•	Quantization (int8 vs full precision) accounts for roughly +2% CER on-device.
•	Audio front-end: our in-browser feature extraction diverged slightly from the model’s native one; correcting it already moved the full-precision result from 16.5% → 14.5%, close to the native band.
•	Same decoder, same scoring — no difference there.
Bottom line: the legacy system is not more accurate because of a better model — it runs the full-precision model with native preprocessing on a server. Running that same full model on our own server reproduces that accuracy (it is the same recipe). On-device stays slightly lower because of compression, and even that is closable.
6. What was built in this phase
•	Exported and packaged the Sanskrit model to ONNX and int8 (~140 MB), with the in-browser audio→features→inference→text pipeline (the legacy system ran the model only on the server).
•	Rebuilt the scoring engine (the legacy four-score comparator) and hardened it — calibrated penalties; ignores recognition noise (stray digits, accent marks); tolerant of subtle effects the recognizer often misses (e.g. word-final nasal); clear handling for “couldn’t hear you” and “wrong verse.”
•	In-context feedback — the exact mispronounced syllable is highlighted within the verse, colour-coded by error type.
•	Faster on-device recognition — multi-threaded execution cut a sample clip from ~13s to ~3s (≈ 4.3×).
•	Redesigned practice UI — one part at a time with Back/Next and a read-along highlight (synced to the teacher audio, and paced while recording).
•	Smart touchless trainer — fully hands-free, teacher-style progression (part → pair → half → whole), auto-records, auto-advances on ≥ 92%, with pause and full feedback after each attempt.
•	Engine switch — a live toggle to compare the on-device and server engines in the real environment before standardising.
•	Cross-browser fix — recording now works on Safari (and others), not only Chrome.
•	Quality: automated tests passing (engine 41, web 26); production build verified clean.
7. Deployment options (under decision)
The same model can run in two places; we plan to offer both:
•	A — On our backend server (online default). Run the full-precision model on our own API — the legacy recipe, on our infrastructure → legacy-level accuracy, and no large download to the user.
•	B — Truly offline in the browser (opt-in / offline app). The compact model loads into the browser once and runs locally — works with no network, at slightly lower accuracy.
Option B is built. Option A reuses the same inference engine and needs an API endpoint added. Because the model and method are identical to the legacy system, Option A is essentially owning the legacy capability on our own stack — the decision is about ownership and infrastructure, not about accepting a less-accurate model.
8. Status & remaining steps
The feature is built, tested, and production-ready pending standard deployment steps:
•	Merge the feature branch and deploy the web build.
•	Deploy the matching backend change (so the verses load in production).
•	Set production configuration (API address, default engine).
•	Confirm the server endpoint allows the production website (access policy).
•	Decide between using the existing legacy server, or standing up the same full model on our own server (Option A), for the online path.
