# Prober.ai: Gated Inquiry-Based Feedback via LLM-Constrained Personas for Argumentative Writing Development

Ran Bi, Shiyao Wei, Yuanyiyi Zhou (2026). arXiv.

## Summary

Prober.ai presents a writing environment that asks students targeted questions about their arguments and requires a written reflection before unlocking revision guidance. Persona-based questioning and structured model outputs turn the feedback sequence into an explicit part of the learning design.

## 方法与解读

Prober.ai 通过角色化提问帮助学生检查论证，并要求学生先书面反思，再解锁修改建议。核心贡献是写作反馈的交互机制与系统设计。

## Method

System design and prototype implementation; persona-constrained questions and a Challenge/Unlock interaction.

## Scope

Controlled learning benefits and reductions in cognitive debt have not been established. Student evaluation studies are planned. The author confirms that HTML v2 describes the later OpenAI Build Week iteration; the earlier abstract describes the Gemini / NYEdTech Hackathon version.

## Relevant citation contexts

Reflection-gated AI writing feedback, persona-based inquiry, and prototype design for argumentative writing support.

## Sources

- https://arxiv.org/abs/2605.05598
- https://arxiv.org/html/2605.05598v2
- https://github.com/ranbix666/EDTech-Hackathon/blob/main/README.md

## BibTeX

```bibtex
@misc{prober-ai,
  title = {Prober.ai: Gated Inquiry-Based Feedback via LLM-Constrained Personas for Argumentative Writing Development},
  author = {Ran Bi and Shiyao Wei and Yuanyiyi Zhou},
  year = {2026},
  url = {https://arxiv.org/abs/2605.05598},
  doi = {10.48550/arXiv.2605.05598},
  eprint = {2605.05598},
  archivePrefix = {arXiv}
}
```

## Publication status and provenance

arXiv

See linked original sources.

## Abstract

The proliferation of large language models (LLMs) in educational settings has paradoxically undermined the cognitive processes they purport to support. Students increasingly outsource critical thinking to AI assistants that generate polished text on demand, resulting in measurable cognitive debt and diminished argumentative reasoning skills. We present Prober.ai, a web-based writing environment that inverts the conventional AI-tutoring paradigm: rather than generating or rewriting student text, the system constrains an LLM—OpenAI GPT-5.6, accessed through the Responses API with schema-constrained Structured Outputs—through persona-specific system prompts to produce only targeted, inquiry-based questions about argumentative weaknesses. A two-phase interaction architecture—Challenge and Unlock—implements a pedagogical friction mechanism whereby revision suggestions are gated behind an intelligent reflection gate: the student’s written defense is first assessed for substance and, if it is thin, coached rather than answered, so that cognitive effort provably precedes support. The system is grounded in Toulmin’s argumentation theory, research on peer feedforward questioning mechanisms, and evidence on AI-induced cognitive debt, and it is fully instrumented for classroom study. A functional prototype was developed during OpenAI Build Week, with the application itself engineered using Codex (running on the GPT-5.6 Terra model) as the coding agent. We describe the system architecture, the methodology for constraining GPT-5.6 to pedagogically aligned JSON schemas via Structured Outputs, the design of the reflection gate, and implications for scalable, cognition-preserving AI integration in writing education.
