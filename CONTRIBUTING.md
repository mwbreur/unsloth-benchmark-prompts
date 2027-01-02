# Contributing

Thanks for looking at these benchmark prompts. It is a small hobby
collection, maintained in spare time — contributions are welcome, and review
can take a while. A friendly ping on a quiet PR after a week or two is fine.
Everyone taking part is expected to follow the
[Code of Conduct](./CODE_OF_CONDUCT.md).

## What fits here

- A new benchmark prompt: a self-contained, challenging task (code
  generation, 3D graphics, physics, audio, software architecture, …) that
  says clearly what to build and how success can be judged.
- A fix or clarification to an existing prompt, or to the README table.
- A short note (in an issue) on how a prompt behaved on a model you tried:
  model name/version, what it produced, and where it fell short. That kind
  of field report is genuinely useful.

## Adding or changing a prompt

1. Put the prompt in `prompts/` as its own Markdown file, named
   `prompt-<short-name>.md` (see the existing files for the pattern).
2. Add a row for it to the Benchmark Scenarios table in
   [`README.md`](./README.md): what it builds, and which capabilities it
   tests.
3. Add a short entry under `## [Unreleased]` in
   [`CHANGELOG.md`](./CHANGELOG.md).
4. Keep prompts self-contained. If a prompt assumes a particular
   environment (local vendor modules, a deployment folder, a library
   version), say so in the prompt itself so someone else can adapt it.
   Do not include private machine details — hostnames, local paths from
   your own setup, credentials, or private URLs. The shared base rules the
   prompts were evaluated under live in [`AGENTS.md`](./AGENTS.md); note
   that file is instructions for the *models being benchmarked*, not for
   contributors.

## Pull requests and questions

- Work on a short-lived branch; open the PR against `main`. Keep it focused:
  one prompt (or one fix) per PR is easiest to review.
- Say what changed and why, and — for a new prompt — whether you have run
  it against a model yet, and which one. "Not run yet" is a perfectly good
  answer; just say so honestly.
- Questions and ideas belong in
  [issues](https://github.com/mwbreur/unsloth-benchmark-prompts/issues)
  (Discussions are not enabled for this repo).

## Security issues

Do not open a public issue — see [`SECURITY.md`](./SECURITY.md).

## License

Contributions are accepted under the project's [MIT](./LICENSE) license.
