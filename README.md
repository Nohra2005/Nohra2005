## Tatiana Nohra

Computer Science & Engineering student at the American University of Beirut, graduating June 2027. GPA 4.00, Full Presidential Merit Scholarship. Exchange semester at the University of Sydney.

I work on machine learning that runs on small devices and on data from athletes. I am a triathlete and the founder of the AUB Running Club. US citizen.

[Portfolio](https://tatiana.tatiananohra5.workers.dev) · [LinkedIn](https://linkedin.com/in/tatiana-nohra) · [Email](mailto:tatiananohra5@gmail.com)

### Work

**Oculi AI, Machine Learning Engineering Intern** (06/2026 to 08/2026)
Quantized a person detector to int8 TFLite for a camera chip and tested it on 5 videos. The accuracy drop came from resizing frames to the chip's 128×64 input, not from quantization. A resize that keeps the sensor's colour pattern recovered 6 F1 points. Also fixed the dark-pixel noise correction and showed with a control run that denoising could add at most about 0.03 mAP, so the planned follow-up was dropped.

**Wildfire spread model, VIP research with Prof. Bilal Kaddouh** (09/2026 to now)
Rebuilt the team's fire spread model on the Rothermel equations, one step at a time: real time, wind, slope, intensity, starting from a fire perimeter, wind and fuel moisture that change over time. Checked against FlamMap 6 and FARSITE: fire shape overlap 0.96 to 0.99.

### Projects

| Project | What it is |
|---|---|
| [TriCoach](https://tricoach.tatiananohra5.workers.dev/?demo) | Daily triathlon session written from Garmin data and a morning check-in, checked against fixed training rules and sent to the watch. Used by 3 athletes. React, TypeScript, Cloudflare Workers, D1, Groq. |
| [Locus](https://github.com/Nohra2005/locus) | Visual fashion search: YOLOv8 finds the item, Fashion-CLIP embeds it, Qdrant returns the closest products. Recall@5 of 0.97 against 0.12 for keyword search. Kubernetes on Azure, MLflow, Grafana. |
| [Clubops](https://github.com/Nohra2005/ClubOps) | Agent that keeps a student club's know-how across cabinet handovers and drafts its event paperwork. Every action waits for a person's approval. Three-person team, in progress. |
| [Maguy](https://github.com/Nohra2005/openear) · [ReAct version](https://github.com/Nohra2005/C4) | Sales assistant for OpenEar that answers only from the store's files, with a second model call that rejects invented facts. Tested 14 setups on 10 questions each. |
| [Jumanji](https://github.com/Nohra2005/Jumanji-Board-Game) | Board game with 20 Hall-effect sensors, 4 ultrasonic sensors and a BLE die on an ESP32, run from a Raspberry Pi. Four-person team, University of Sydney. |

### Tools

Python, TypeScript, C++, Java · PyTorch, TensorFlow Lite, YOLOv8, CLIP, Qdrant · FastAPI, React · Docker, Kubernetes, Azure, Cloudflare Workers, GitHub Actions, MLflow · ESP32, Raspberry Pi
