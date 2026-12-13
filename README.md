| 🇺🇸 [en](README.md) | 🇧🇷 [pt-BR](README.pt-BR.md) |
|---|---|

# Social Medias

Social media content managed as code: Markdown posts and video scripts per network and language, with agent-agnostic AI skills.

It complements the blog [cpzjunior.github.io](https://cpzjunior.github.io/), where many of the topics come from.

## Structure

| Folder | Description |
|---|---|
| [`.skills`](.skills/) | AI skills, in English, to write, adapt, and translate content. |
| [`brand`](brand/) | Voice, the role of each social network, and language policy. |
| [`content`](content/) | One folder per topic, with one file for each network where it will be published. |

### Content Organization

Each topic has its own folder in `content/`, with a `brief.md` and one file per network and language, following the `network.language.md` pattern:

```
content/001-topic/
├── brief.md
├── linkedin.en.md
├── linkedin.pt-BR.md
└── x.en.md
```

A topic only gets files for the networks where it makes sense to publish it. Supported networks: Facebook, Instagram, LinkedIn, X, and YouTube.

## Languages

The READMEs are originally written in Brazilian Portuguese.

- `README.md`: English translation.
- `README.pt-BR.md`: original and canonical version.

Social media content starts in English and may have Portuguese, Italian, and Spanish versions.

## Publishing

The skills only produce text proposals for review. Publishing to social networks is always done manually.

## License

This repository is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You may reproduce, redistribute, translate, adapt, and create derivative works from this content, including for commercial purposes, provided that proper attribution is given.
