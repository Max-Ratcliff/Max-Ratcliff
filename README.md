# Max Ratcliff

I study applied mathematics and computer engineering at UC Santa Cruz. I work on scientific machine learning and parallel computing.

[Project portfolio](https://ratcliff.cc/portfolio.pdf) · [Resume](https://ratcliff.cc/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/max-ratcliff/) · max@ratcliff.cc

## Selected projects

- **[C++ work scheduling](https://ratcliff.cc/projects/scheduling/)**. With eight threads, batched work stealing cut median runtime from 6.39 to 3.58 seconds on an uneven workload. The write-up includes all five runs per configuration.
- **[MEDIDA for epidemics](https://github.com/Max-Ratcliff/AM170B-Medida-Epidemiology)**. I tested whether a model correction learned in one country transferred to another. Lower one-step errors did not guarantee better 14-day forecasts.
- **[Drone routing](https://github.com/Max-Ratcliff/AM170A-Drone-Flight)**. I modeled drag, wind and hover power. Optimizing for energy saved up to 8.55% in simulation compared with optimizing for distance.

## Engineering experience

At NASA’s Jet Propulsion Laboratory, I built a pipeline for Mars image captioning data. I used fuzzy matching to flag likely errors in Whisper transcripts. A language model then used a dictionary of target names to correct them. I collected mentions in transcripts and mission logs, then retrieved each target’s images. The coordinates attached to each image told the captioning model where to look.

At American Megatrends, I helped engineers connect existing language model infrastructure to a LiteLLM configuration. I implemented and tested guardrails and documented how to customize them.

[More projects and reports](https://ratcliff.cc/projects/)
