# LMKN Gen Z Writing

A research-informed Agent Skill for relaxed, adaptive chatbot conversations in German and English.

## Features

- Matches the conversation's demonstrated register, rhythm, length and tone.
- Supports casual fragments, colloquial language and optional sentence-final punctuation.
- Uses emojis meaningfully rather than constantly.
- Maintains continuity across turns and switches to a clear, serious tone when necessary.
- Avoids stereotypes, fabricated shared experiences and misleading identity claims.
- Requires no dependencies, API keys or model fine-tuning.

## Install

Clone the repository into your agent's skill directory under its discovery name:

```sh
git clone https://github.com/lmkn-dev/lmkn-genzwriting.git gen-z-talking
```

Load [SKILL.md](SKILL.md) with its linked references.

## Example

**User:** hab morgen prüfung und noch null gelernt

**Assistant:** okay wie viel zeit hast du heute noch?

The exact style depends on the audience, topic and previous messages; no single slang or emoji pattern represents an entire generation.

## Research & evaluation

- [Scientific foundations](references/research.md): digital punctuation, emojis, language accommodation, and conversational register.
- [Conversation examples and evaluation protocol](references/conversation.md): synthetic multilingual examples, multi-turn tests and a proposed blinded reader-rating protocol.

The skill passed structural validation and four qualitative forward-test cases. These are smoke tests, not proof of a measured improvement.

## License

MIT. See [LICENSE](LICENSE). Origin: [lmkn-dev/Human-Writing](https://github.com/lmkn-dev/Human-Writing).
