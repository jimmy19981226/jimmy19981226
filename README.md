# James Chen

**Software Engineering · Applied AI · Machine Learning**

M.S. Computer Science student at Brigham Young University (Provo, Utah). I build full-stack and mobile applications, and I train, evaluate, and debug language models.

**Open to full-time Software Engineering and AI/ML Engineering roles.** · [LinkedIn](https://www.linkedin.com/in/chen1226/) · [All repositories](https://github.com/jimmy19981226?tab=repositories)

## 🧠 AI / ML

**[Frontier AI-Text Detection](https://github.com/jimmy19981226/frontier-ai-text-detection)** · Deep learning research · PyTorch, Transformers, PEFT, vLLM, Slurm\
Fine-tuned Qwen3 detectors (1.7B–32B, LoRA/DoRA) miss about half of the text from an unseen frontier model (Claude). Training on a frontier model instead (Kimi K2.6, a 1T-parameter MoE served with vLLM on 8 × A100) raises Claude macro-F1 from 0.77 to 0.96 at the same data size, across three seeds.\
[Results](https://github.com/jimmy19981226/frontier-ai-text-detection#results) · [Method](https://github.com/jimmy19981226/frontier-ai-text-detection#method)

**[Agentic LLM Reliability Benchmarks](https://github.com/jimmy19981226/A-Multi-Dimensional-Evaluation-Framework-for-Agentic-LLMs)** · Research implementation · PyTorch, Transformers\
Compares base and instruction-tuned models on conversation, tool planning, safety, and task fidelity, with validated judge outputs and per-example exports. Reported study results are kept separate from software validation.\
[Evaluation design](https://github.com/jimmy19981226/A-Multi-Dimensional-Evaluation-Framework-for-Agentic-LLMs#evaluation-design) · [Results and evidence audit](https://github.com/jimmy19981226/A-Multi-Dimensional-Evaluation-Framework-for-Agentic-LLMs/blob/main/docs/RESULTS.md)

**[Bayesian Trajectory Selection](https://github.com/jimmy19981226/bayesian-trajectory-selection)** · Research · NumPy, MC dropout, mutual information, PEFT/LoRA\
Selects teacher-generated math reasoning data by epistemic uncertainty, with a laptop demo, a reconstructed training pipeline, and tests; documents which original results are not yet reproduced.\
[Offline demo](https://github.com/jimmy19981226/bayesian-trajectory-selection#quick-start) · [Method](https://github.com/jimmy19981226/bayesian-trajectory-selection/blob/main/docs/METHOD.md) · [Evidence and limitations](https://github.com/jimmy19981226/bayesian-trajectory-selection/blob/main/docs/RESULTS.md)

## 🛠 Software Engineering

**[AI Stock Studio](https://github.com/jimmy19981226/stock-tracker)** · Personal project · Python / FastAPI, SwiftUI, React, SQLAlchemy\
Taiwan/US portfolio app with a native iOS client, a web dashboard, and an AI assistant whose proposed edits the user approves before saving. The backend implements Taiwan moving-average and US FIFO cost accounting.\
[Product screenshots](https://github.com/jimmy19981226/stock-tracker#product-tour) · [Engineering decisions](https://github.com/jimmy19981226/stock-tracker#engineering-decisions) · [Code review guide](https://github.com/jimmy19981226/stock-tracker#review-guide)

**[AI Audio Transcriber](https://github.com/jimmy19981226/ai-audio-transcriber)** · Fork and extensions · Python, faster-whisper, Gradio\
Local speech recognition with LLM cleanup, summaries, and translation. Extends [kennionblack's upstream project](https://github.com/kennionblack/ai-audio-transcriber) with bounded agent execution, explicit failure propagation, and regression tests.\
[Example output](https://github.com/jimmy19981226/ai-audio-transcriber#example-workflow) · [Review guide](https://github.com/jimmy19981226/ai-audio-transcriber#review-guide)

**[CalmCloud](https://github.com/jimmy19981226/CalmCloud)** · Android client prototype · Kotlin, Retrofit, JUnit\
Mood, sleep, and stress tracking with visual summaries and a testable chat request layer; the backend is an external dependency.\
[Architecture and setup](https://github.com/jimmy19981226/CalmCloud#architecture)

## Skills

- **Applications:** Python, FastAPI, SwiftUI, React, Kotlin, Retrofit, SQLite, PostgreSQL
- **AI/ML:** PyTorch, Hugging Face Transformers and PEFT (LoRA, DoRA), vLLM, model evaluation, uncertainty estimation, representation analysis
- **Infrastructure:** Slurm on multi-GPU A100 clusters, tensor-parallel inference, GitHub Actions
- **Verification:** pytest, unittest, JUnit, native iOS tests, multi-seed experiments, reproducible run metadata
