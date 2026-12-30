# Sprite Atlas Packing Spec Skill for ChatGPT/Codex

![MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

![Animated demo](demo.gif)


A sprite atlas packing spec skill for ChatGPT/Codex that specifies sprite atlas packing: trimming, padding, naming, and engine import metadata.

This sprite atlas packing spec is for creators and builders who use ChatGPT/Codex and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable sprite atlas packing spec workflow instead of improvising each time.

**Platform:** for ChatGPT/Codex  
**Tier:** Intermediate (Sedang)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## What it produces

A complete sprite atlas packing spec deliverable: trim transparent borders with anchor offsets; padding and bleeding prevention rules; naming convention encoding state/frame; atlas metadata format for the engine; import test and visual diff checklist.

## Install

To install this sprite atlas packing spec: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (sprite set and sizes; target engine; animation states; memory budget), then ask it to run the sprite atlas packing spec workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Character atlas spec.

Output (shortened):

> Packing and metadata.

See `examples.md` for three worked examples.

## Guardrails

- Keep source sprites versioned separately.
- Verify anchors after trimming, not before.

## FAQ

**Is this sprite atlas packing spec official?** No. It is an independent, MIT-licensed skill for ChatGPT/Codex, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Subagent Verification Gate Spec Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-subagent-verification-gate-spec)
- [Multimodal Rag Document Grounding Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-multimodal-rag-document-grounding)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
