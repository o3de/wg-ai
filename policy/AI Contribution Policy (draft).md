# O3DE AI Contribution Policy

> **Status: DRAFT. Not ratified.** This is the WG-AI starting point, taken from the strawman principles in [o3de/tsc#159](https://github.com/o3de/tsc/issues/159). It is not project policy until the TSC ratifies it.

O3DE takes a human-centered approach to AI adoption and use. As such, we've crafted our AI policy to reflect that, through established guiding principles and the rules that come of it.

## Principles

1. **Humans come first.** Regardless of the tools in use, O3DE is written by and for humans. All decisions regarding automated tooling should ask "does this prioritize the human experience?"
2. **Generative AI is one tool among many options.** Not everyone chooses to use Generative AI tools in their workflows, just like not everyone uses Visual Studio or Blender. O3DE seeks to respect those choices and not structurally block those who choose other tools.
3. **Open Source should close the Digital Divide, not widen it.** O3DE is meant to increase access to game development. Not everyone has access to any Generative AI technology, let alone things like frontier models, and certain paths of GenAI reliance can be self-perpetuating, requiring the tools to even participate, and thus locking out those without access. We want to specifically avoid those paths and instead seek out the paths that increase access for more people.

## Rules

1. **A human is responsible.** The person who signs off a contribution under the DCO owns it, whatever tools produced it.
2. **Understand what you submit.** Contributors must be able to explain and defend every change in their PR.
3. **Disclose meaningful AI assistance** in the PR description. Disclosure isn't alone a reason to reject a PR.
4. **Keep PRs and discussions human-reviewable.** A PR must solve one, discrete problem, preferably that's already been articulated in a GitHub issue or RFC. Large mechanical changes are allowed when labeled as mechanical and previously articulated and planned. Likewise, all prose submissions, including but not limited to documentation, issues, PRs, comments, and discussions, should be in plain language, and communicate clearly to human readers.
5. **Respect licensing.** Follow the [Linux Foundation Generative AI Policy](https://www.linuxfoundation.org/legal/generative-ai): the tool's terms must allow contributing its output, and any third-party material it reproduces must be properly licensed and attributed.
6. **AI assists reviewers but never replaces them.** AI reviews are advisory, and a human approves and merges.
7. **Any PRs that violate these rules are subject to closure.** Maintainers are empowered to take the action they deem appropriate, up to and including closing PRs that do not follow these rules. They are also empowered to enact and enforce moderation rules to handle accounts that repeatedly or grossly violate them.

## Definitions

- **Meaningful AI assistance** means any use of an agentic or largely automated workflow in which a modern Generative AI technology is in use.
- **Mechanical changes** are changes that are purely for organizational purposes and by design do not change any logic or behavior. For example, moving a Gem from a nested folder and into the top-level Gems folder is a mechanical change. These changes should be done with git commands (such as `git mv`) whenever possible, to properly reflect the changes being made. Both Issues/Discussions and PRs should be labeled with `mechanical` or other indicator to denote it as such, and to allow for appropriate verification.
