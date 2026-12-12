# Survey Solutions AI Agent Prompt

Open-source **master prompt** for helping users work with the World Bank's **Survey Solutions** platform.

This repository contains the prompt itself and a small amount of supporting root-level documentation.
It does **not** include the hosted web app code.

## Live hosted app

If you want a ready-to-use browser version, the hosted app is available here:

- <https://surveysolutions.impactengines.ai/>

That hosted app is a separate implementation and is not part of this repository.

## What is in this repository

- the master prompt
- minimal supporting notes in the repository root
- MIT license and contribution guidance

## Prompt file

- `prompt/master-prompt.md`

## Model notes

The prompt was originally developed and iterated with **Gemini Pro-class models**.

The current hosted web app uses **Gemini 2.5 Flash** for affordability and practical BYOK usage, but the prompt itself is portable and can be adapted to:

- Gemini
- OpenAI GPTs
- Claude
- local models
- other custom LLM wrappers

As always, generated Survey Solutions logic should be tested carefully in a real questionnaire.

## What the prompt is designed to do

- Explain how Survey Solutions works
- Help users design questionnaires
- Write and explain Survey Solutions C# for:
  - enabling conditions
  - validations
  - variables
- Help users reason through lookup tables, roster behavior, rowcode quirks, and related implementation issues

## Using this prompt with different AI platforms

### Gemini Gems

Helpful starting points:

- <https://support.google.com/gemini/answer/15235603?hl=en>
- <https://support.google.com/gemini/answer/15236321?hl=en>

### OpenAI Custom GPTs

Helpful starting points:

- <https://help.openai.com/en/articles/8554397-creating-and-editing-gpts>
- <https://help.openai.com/en/articles/9358033-key-guidelines-for-writing-instructions-for-custom-gpts>

### Claude

Helpful starting points:

- <https://support.anthropic.com/en/articles/10185728-understanding-claude-s-personalization-features>
- <https://support.anthropic.com/en/articles/10181068-configuring-and-using-styles>

## Repository structure

```text
survey-solutions-ai-agent-prompt/
  prompt/
    master-prompt.md
  CONTRIBUTING.md
  LICENSE
  README.md
```

## License

Released under the **MIT License**. See `LICENSE`.

## 12 December 2026 revision

Upload guidance follows each feature’s template. Roster examples separate copyable expressions from their destination variables.
