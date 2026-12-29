<img src="https://raw.githubusercontent.com/Angrajkarn/Angrajkarn/main/assets/karn-banner.svg?v=3" width="100%" alt="Karn Kumar · AI · Machine Learning · Data Science · Full-Stack · Bengaluru, India" />

<p align="center">
  <a href="#machine-learning"><strong>Machine learning</strong></a> &nbsp; · &nbsp;
  <a href="#open-source"><strong>Open source</strong></a> &nbsp; · &nbsp;
  <a href="#projects"><strong>Projects</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Angrajkarn?tab=repositories"><strong>All repositories ↗</strong></a>
</p>

I build tools for multilingual speech, model evaluation and AI agents. I like tracking down small details that change what a system does, from a line break in a Hindi message to the shape of a training label.

## Machine learning

### How did a perfect classifier score 50%?

I gave a decision tree two easily separable classes. It scored 100% on three bootstrap splits. Then I put the same labels in a single column, and the reported accuracy fell by nearly half.

<a href="https://github.com/rasbt/mlxtend/pull/1379"><img src="https://raw.githubusercontent.com/Angrajkarn/Angrajkarn/main/assets/bootstrap-scores.svg" width="100%" alt="Synthetic mlxtend test with single-column labels. The three scores changed from 51.8%, 50.0% and 52.0% to 100% each after the scoring fix." /></a>

NumPy compared every prediction with every label. My patch turns a single column into a vector so each prediction is compared with its own label. **The model stayed the same.** Only the scoring changed.

[Reproduce the bug ↗](https://github.com/rasbt/mlxtend/issues/1378) &nbsp; · &nbsp; [Review the mlxtend patch ↗](https://github.com/rasbt/mlxtend/pull/1379)

## Open source

| Selected pull requests | Proposed change |
| :--- | :--- |
| [OpenAI Whisper #3004](https://github.com/openai/whisper/pull/3004) | Transcribe “one hundred and 20 dollars” as `$120` instead of `100 $20`. |
| [AI4Bharat IndicLID #14](https://github.com/AI4Bharat/IndicLID/pull/14) | Keep mixed-script text on the same language detection path when a space becomes a line break. |
| [Sarvam AI SDK #6](https://github.com/sarvam-ai/ai-sdk/pull/6) | Decode Base64 audio before uploading it for transcription. |
| [AI4Bharat IndicTrans2 #141](https://github.com/AI4Bharat/IndicTrans2/pull/141) | Prevent nested translation markers around email addresses, URLs and Hindi hashtags. |
| [FlagEmbedding #1686](https://github.com/FlagOpen/FlagEmbedding/pull/1686) | Stop searching after the first matching answer when measuring retrieval recall. |

[Browse all public pull requests ↗](https://github.com/search?q=is%3Apr+author%3AAngrajkarn+is%3Apublic&type=pullrequests)

## Projects

### [IndicVoiceLab](https://github.com/Angrajkarn/IndicVoiceLab) · Multilingual speech

How should a voice assistant read a delivery update in Hinglish?

> Hello Karn, aapka order **25 December** ko HSR Layout mein deliver hoga.  
> Hello Karn, आपका order **पच्चीस दिसंबर** को HSR Layout में deliver होगा.

Reviewers can hear both versions, inspect each edit and decide whether the date and place name still sound right.

[Original audio](https://github.com/Angrajkarn/IndicVoiceLab/blob/main/sample0-0.wav) &nbsp; · &nbsp; [Revised audio](https://github.com/Angrajkarn/IndicVoiceLab/blob/main/sample0-1.wav)

### [Credit score classification](https://github.com/Angrajkarn/credit-score-classification-) · Data science

A LightGBM experiment that predicts monthly credit categories from customer history. Each prediction feeds into the following month, making it possible to study how errors carry forward.

### [Twiggy Genie](https://github.com/Angrajkarn/Twiggy-Genie) · Conversational AI

A simulated food-ordering assistant that checks dietary restrictions and budgets before checkout. The web chat and MCP server share [the same eight tools](https://github.com/Angrajkarn/Twiggy-Genie/blob/main/ARCHITECTURE.md).

### [VYOM](https://github.com/Angrajkarn/VYOM) · Agent runtime

A local-first project for running tasks across browsers, terminals and APIs, with checks to verify what each action accomplished.

---

**Data & ML** &nbsp; Python · NumPy · pandas · scikit-learn · LightGBM  
**Web & infrastructure** &nbsp; FastAPI · TypeScript · React · Next.js · PostgreSQL · Docker
