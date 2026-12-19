<<<<<<< HEAD
---
name: technical-readme
description: Create polished, detailed, GitHub-ready README.md files for software projects. Use when asked to write, generate, improve, or restructure a project's README.
---

# Technical README Skill

## Purpose

Create a README that feels like the README of a mature, well-maintained open-source project: visually clear, technically useful, easy to scan, and honest about the project's current state.

Use the supplied project files, source code, documentation, release metadata, and explicit user input as the source of truth. Do not invent capabilities, compatibility, commands, benchmarks, links, badges, security properties, or project status.

## Operating principles

1. **Inspect before writing.** Explore the repository and identify its purpose, stack, structure, entry points, setup process, configuration, tests, build commands, platforms, license, and contribution guidance.
2. **Evidence over assumptions.** Every technical claim must be supported by repository evidence or explicit user input. If a detail is unknown, omit it or mark it clearly as a placeholder requiring confirmation.
3. **Lead with the product.** The opening should explain what the project is, who it is for, and its main value in one concise sentence.
4. **Progressive disclosure.** Put the information most readers need first. Move advanced implementation details into collapsible sections where appropriate.
5. **Show, don't merely tell.** Prefer real commands, examples, tables, architecture diagrams, screenshots, and concrete feature descriptions.
6. **Keep it maintainable.** Avoid duplicated explanations, unnecessary adjectives, oversized sections, and decorative clutter.
7. **Never fake completeness.** Do not add empty sections simply to match a template. Include only sections that make sense for this project.

## Workflow

### 1. Inspect the project

Before drafting, inspect the available repository context. Use the relevant files and tools available in the environment.

Look for:

- Project name and short description
- Main language, frameworks, libraries, and runtime
- Supported operating systems, architectures, and versions
- Installation and release distribution methods
- Quick-start and first-run instructions
- Main features and their maturity or limitations
- Configuration files, environment variables, and secrets requirements
- Build, test, lint, format, and packaging commands
- High-level architecture and important modules/packages
- Data flow, external services, APIs, and persistence
- Security and privacy implications, only when documented
- Roadmap, contributing guide, code of conduct, and license
- Existing screenshots, demos, logos, diagrams, and project links

Useful files often include `Cargo.toml`, `package.json`, `pyproject.toml`, solution/project files, `Makefile`, CI workflows, `.env.example`, configuration files, `LICENSE`, `CONTRIBUTING.md`, and existing docs.

Do not expose secrets or copy real credentials into the README. Refer to environment variable names and explain how to provide values safely.

### 2. Establish the README's audience

Choose the primary audience based on the project:

- **Users:** installation, requirements, quick start, features, troubleshooting.
- **Developers:** architecture, local development, tests, build process, contribution.
- **Both:** provide a short user path first, then developer details.

Do not make the reader understand the internals before they can understand what the project does.

### 3. Plan the structure

Select sections from the following catalogue. Reorder or omit them when the project requires it.

| Section | Include when |
|---|---|
| Hero / title | Always |
| One-line description | Always |
| Badges | When targets and badge URLs are verified |
| Navigation links | When the README is long enough to benefit |
| Demo / screenshot | When real assets exist |
| Notice / disclaimer | When affiliation, compatibility, or experimental status needs clarification |
| Installation | When users can install or download the project |
| Quick start | When there is a meaningful first-use workflow |
| Features | When the project has multiple user-facing capabilities |
| Platforms / compatibility | When support differs by OS, architecture, or runtime |
| Usage / examples | When commands or API examples help users |
| How it works | When architecture or data flow is non-trivial |
| Configuration | When settings or environment variables exist |
| Build from source | When contributors can build it locally |
| Development / tests | When developers need repeatable commands |
| Roadmap | Only when a real roadmap exists |
| Contributing | When contribution instructions exist or are requested |
| Credits | When attribution is relevant |
| License | Only when the actual license is known |
| Support / community | When real support channels exist |

### 4. Write the hero

Use a compact, centered hero when it suits the project:

- Project logo or icon, if an existing asset is available
- H1 project name
- Bold one-line description
- A small row of meaningful badges
- Short anchor navigation for long READMEs
- Demo image or video link, if available

Example layout (adapt it; do not copy unsupported details):

```html
<div align="center">

  <img src="path/to/logo.png" alt="Project logo" width="112">

  # Project Name

  **A concise explanation of what the software does and where it runs.**

  [![Language](verified-badge-url)](verified-project-url)
  [![License](verified-license-badge-url)](LICENSE)

  [Install](#install) · [Features](#features) · [How it works](#how-it-works)

</div>
```

Rules:
- Use relative paths for repository assets where possible.
- Add meaningful alt text to images.
- Never invent badge endpoints or imply a badge is current without checking its source.
- Avoid badge overload. Keep only useful signals such as language, platform, version, license, build status, or community.
- Do not use a centered hero if it makes the project less readable or accessible.

### 5. Write installation and quick start

Make installation actionable and platform-specific where needed.

For each method, provide:
- The supported platform or prerequisite
- The exact command or download location
- The next step after installation
- Known caveats, permissions, or manual setup

Use fenced code blocks with the correct language identifier (`bash`, `powershell`, `toml`, `json`, etc.).

Never fabricate a package manager command. Confirm it from manifests, release workflows, or official project documentation.

### 6. Present features clearly

Group related features into categories rather than producing one enormous list.

For long feature lists, use GitHub-compatible collapsible sections:

```html
<details>
<summary><b>Category name</b></summary>

- Specific, user-visible capability
- Another verified capability

</details>
```

Describe what users can actually do. Distinguish stable, experimental, incomplete, and planned functionality. Put important limitations near the relevant feature instead of hiding them.

### 7. Explain platforms and compatibility

Use a table when the same dimensions can be compared across platforms.

Possible columns:
- Platform
- Download format
- Runtime or sign-in method
- Architecture
- Updates
- Known limitations

Only list combinations that are verified. Use `Not supported`, `Not tested`, or `Unknown` accurately rather than treating them as equivalent.

### 8. Explain architecture when useful

For projects with meaningful internal structure, describe the main components and how they communicate.

Prefer:
- A Mermaid diagram for maintainable architecture or flow diagrams
- A concise text diagram when Mermaid is unsuitable
- A table mapping modules/packages to responsibilities
- A short explanation of important runtime or data-flow steps

Example Mermaid format:

```mermaid
flowchart TD
    A[User interface] --> B[Application state]
    B --> C[Core services]
    C --> D[(Local storage)]
    C --> E[External API]
```

The example is illustrative only. Replace every node and relationship with verified project details. Do not infer architecture from folder names alone; inspect the implementation.

### 9. Document development commands

Include only commands that exist and are relevant. Typical categories:

| Task          | Command          |
| ------------- | ---------------- |
| Run locally   | Verified command |
| Run tests     | Verified command |
| Format        | Verified command |
| Lint          | Verified command |
| Build release | Verified command |

Explain required system dependencies and platform-specific steps. Do not claim tests pass unless they were actually run and passed.

### 10. Add project-specific details

Include configuration, security, data storage, troubleshooting, API usage, contribution instructions, or release details when they materially help readers.

For security and privacy:
- Describe only behavior confirmed by code or authoritative project documentation.
- Distinguish local storage from remote transmission.
- Do not claim that data is encrypted, private, anonymous, or never collected unless verified.
- Never publish secrets, tokens, private endpoints, or personal data.

## Style guide

### Voice
- Clear, technical, neutral, and concise.
- Prefer concrete verbs and specific nouns.
- Explain specialized terms when the target audience may not know them.
- Avoid marketing filler such as “revolutionary”, “best-in-class”, “blazing fast”, or “seamless” unless objectively substantiated.

### Markdown
- Use one H1 for the project name.
- Use H2 for major sections and H3 for subsections.
- Keep paragraphs short.
- Use tables for comparisons, not for ordinary prose.
- Use fenced code blocks with language identifiers.
- Use inline code for filenames, commands, paths, flags, and identifiers.
- Use `<details>` for genuinely secondary or lengthy material.
- Keep heading names stable and descriptive so anchor links work.
- Use relative links for files inside the repository.
- Check every internal link, image path, external URL, and anchor when tools permit.

### Content density
- Prioritize information by reader need, not by implementation complexity.
- Avoid repeating installation steps in multiple sections.
- Do not list every source file. Explain only the modules that matter.
- Keep feature bullets independently understandable.
- Put caveats beside the affected instructions or feature.

## Quality checks

Before delivering the README, verify:

- [ ] The project name and summary match the actual project.
- [ ] Every feature claim is supported by evidence.
- [ ] Installation commands and paths are real.
- [ ] Supported platforms and versions are not overstated.
- [ ] Badges, links, images, and anchors are valid or clearly marked for verification.
- [ ] Code examples match the project's actual interfaces and conventions.
- [ ] Architecture diagrams reflect inspected code.
- [ ] Security and privacy statements are evidence-based.
- [ ] Experimental features and limitations are clearly identified.
- [ ] No secrets, private data, or credentials are exposed.
- [ ] Sections are not duplicated or included merely to fill a template.
- [ ] The README renders cleanly as GitHub-flavored Markdown.

If a check cannot be performed, state that it was not verified rather than implying success.

## Output behavior

When asked to create a README:
1. Inspect the project first.
2. Draft the complete `README.md`, not just an outline, unless the user asks for an outline.
3. Preserve existing accurate information and project conventions.
4. Do not overwrite an existing README without first inspecting it.
5. If important facts are missing, use clearly marked placeholders or ask only the essential question(s).
6. After writing, provide a concise summary of what was created and list any unresolved placeholders or checks.

When asked to improve an existing README:
1. Inspect the full existing README and relevant project files.
2. Preserve correct project-specific content.
3. Improve hierarchy, clarity, consistency, and completeness without inventing facts.
4. Return the complete revised README, not isolated snippets, unless the user asks otherwise.

## Final principle

The goal is not to make every README look identical. The goal is to reproduce the qualities of a strong technical open-source README: a polished first impression, a fast path to installation, scannable feature documentation, trustworthy technical detail, and deeper implementation context for contributors.
=======
---
name: technical-readme
description: Create polished, detailed, GitHub-ready README.md files for software projects. Use when asked to write, generate, improve, or restructure a project's README.
---

# Technical README Skill

## Purpose

Create a README that feels like the README of a mature, well-maintained open-source project: visually clear, technically useful, easy to scan, and honest about the project's current state.

Use the supplied project files, source code, documentation, release metadata, and explicit user input as the source of truth. Do not invent capabilities, compatibility, commands, benchmarks, links, badges, security properties, or project status.

## Operating principles

1. **Inspect before writing.** Explore the repository and identify its purpose, stack, structure, entry points, setup process, configuration, tests, build commands, platforms, license, and contribution guidance.
2. **Evidence over assumptions.** Every technical claim must be supported by repository evidence or explicit user input. If a detail is unknown, omit it or mark it clearly as a placeholder requiring confirmation.
3. **Lead with the product.** The opening should explain what the project is, who it is for, and its main value in one concise sentence.
4. **Progressive disclosure.** Put the information most readers need first. Move advanced implementation details into collapsible sections where appropriate.
5. **Show, don't merely tell.** Prefer real commands, examples, tables, architecture diagrams, screenshots, and concrete feature descriptions.
6. **Keep it maintainable.** Avoid duplicated explanations, unnecessary adjectives, oversized sections, and decorative clutter.
7. **Never fake completeness.** Do not add empty sections simply to match a template. Include only sections that make sense for this project.

## Workflow

### 1. Inspect the project

Before drafting, inspect the available repository context. Use the relevant files and tools available in the environment.

Look for:

- Project name and short description
- Main language, frameworks, libraries, and runtime
- Supported operating systems, architectures, and versions
- Installation and release distribution methods
- Quick-start and first-run instructions
- Main features and their maturity or limitations
- Configuration files, environment variables, and secrets requirements
- Build, test, lint, format, and packaging commands
- High-level architecture and important modules/packages
- Data flow, external services, APIs, and persistence
- Security and privacy implications, only when documented
- Roadmap, contributing guide, code of conduct, and license
- Existing screenshots, demos, logos, diagrams, and project links

Useful files often include `Cargo.toml`, `package.json`, `pyproject.toml`, solution/project files, `Makefile`, CI workflows, `.env.example`, configuration files, `LICENSE`, `CONTRIBUTING.md`, and existing docs.

Do not expose secrets or copy real credentials into the README. Refer to environment variable names and explain how to provide values safely.

### 2. Establish the README's audience

Choose the primary audience based on the project:

- **Users:** installation, requirements, quick start, features, troubleshooting.
- **Developers:** architecture, local development, tests, build process, contribution.
- **Both:** provide a short user path first, then developer details.

Do not make the reader understand the internals before they can understand what the project does.

### 3. Plan the structure

Select sections from the following catalogue. Reorder or omit them when the project requires it.

| Section | Include when |
|---|---|
| Hero / title | Always |
| One-line description | Always |
| Badges | When targets and badge URLs are verified |
| Navigation links | When the README is long enough to benefit |
| Demo / screenshot | When real assets exist |
| Notice / disclaimer | When affiliation, compatibility, or experimental status needs clarification |
| Installation | When users can install or download the project |
| Quick start | When there is a meaningful first-use workflow |
| Features | When the project has multiple user-facing capabilities |
| Platforms / compatibility | When support differs by OS, architecture, or runtime |
| Usage / examples | When commands or API examples help users |
| How it works | When architecture or data flow is non-trivial |
| Configuration | When settings or environment variables exist |
| Build from source | When contributors can build it locally |
| Development / tests | When developers need repeatable commands |
| Roadmap | Only when a real roadmap exists |
| Contributing | When contribution instructions exist or are requested |
| Credits | When attribution is relevant |
| License | Only when the actual license is known |
| Support / community | When real support channels exist |

### 4. Write the hero

Use a compact, centered hero when it suits the project:

- Project logo or icon, if an existing asset is available
- H1 project name
- Bold one-line description
- A small row of meaningful badges
- Short anchor navigation for long READMEs
- Demo image or video link, if available

Example layout (adapt it; do not copy unsupported details):

```html
<div align="center">

  <img src="path/to/logo.png" alt="Project logo" width="112">

  # Project Name

  **A concise explanation of what the software does and where it runs.**

  [![Language](verified-badge-url)](verified-project-url)
  [![License](verified-license-badge-url)](LICENSE)

  [Install](#install) · [Features](#features) · [How it works](#how-it-works)

</div>
```

Rules:
- Use relative paths for repository assets where possible.
- Add meaningful alt text to images.
- Never invent badge endpoints or imply a badge is current without checking its source.
- Avoid badge overload. Keep only useful signals such as language, platform, version, license, build status, or community.
- Do not use a centered hero if it makes the project less readable or accessible.

### 5. Write installation and quick start

Make installation actionable and platform-specific where needed.

For each method, provide:
- The supported platform or prerequisite
- The exact command or download location
- The next step after installation
- Known caveats, permissions, or manual setup

Use fenced code blocks with the correct language identifier (`bash`, `powershell`, `toml`, `json`, etc.).

Never fabricate a package manager command. Confirm it from manifests, release workflows, or official project documentation.

### 6. Present features clearly

Group related features into categories rather than producing one enormous list.

For long feature lists, use GitHub-compatible collapsible sections:

```html
<details>
<summary><b>Category name</b></summary>

- Specific, user-visible capability
- Another verified capability

</details>
```

Describe what users can actually do. Distinguish stable, experimental, incomplete, and planned functionality. Put important limitations near the relevant feature instead of hiding them.

### 7. Explain platforms and compatibility

Use a table when the same dimensions can be compared across platforms.

Possible columns:
- Platform
- Download format
- Runtime or sign-in method
- Architecture
- Updates
- Known limitations

Only list combinations that are verified. Use `Not supported`, `Not tested`, or `Unknown` accurately rather than treating them as equivalent.

### 8. Explain architecture when useful

For projects with meaningful internal structure, describe the main components and how they communicate.

Prefer:
- A Mermaid diagram for maintainable architecture or flow diagrams
- A concise text diagram when Mermaid is unsuitable
- A table mapping modules/packages to responsibilities
- A short explanation of important runtime or data-flow steps

Example Mermaid format:

```mermaid
flowchart TD
    A[User interface] --> B[Application state]
    B --> C[Core services]
    C --> D[(Local storage)]
    C --> E[External API]
```

The example is illustrative only. Replace every node and relationship with verified project details. Do not infer architecture from folder names alone; inspect the implementation.

### 9. Document development commands

Include only commands that exist and are relevant. Typical categories:

| Task | Command |
|---|---|
| Run locally | Verified command |
| Run tests | Verified command |
| Format | Verified command |
| Lint | Verified command |
| Build release | Verified command |

Explain required system dependencies and platform-specific steps. Do not claim tests pass unless they were actually run and passed.

### 10. Add project-specific details

Include configuration, security, data storage, troubleshooting, API usage, contribution instructions, or release details when they materially help readers.

For security and privacy:
- Describe only behavior confirmed by code or authoritative project documentation.
- Distinguish local storage from remote transmission.
- Do not claim that data is encrypted, private, anonymous, or never collected unless verified.
- Never publish secrets, tokens, private endpoints, or personal data.

## Style guide

### Voice
- Clear, technical, neutral, and concise.
- Prefer concrete verbs and specific nouns.
- Explain specialized terms when the target audience may not know them.
- Avoid marketing filler such as “revolutionary”, “best-in-class”, “blazing fast”, or “seamless” unless objectively substantiated.

### Markdown
- Use one H1 for the project name.
- Use H2 for major sections and H3 for subsections.
- Keep paragraphs short.
- Use tables for comparisons, not for ordinary prose.
- Use fenced code blocks with language identifiers.
- Use inline code for filenames, commands, paths, flags, and identifiers.
- Use `<details>` for genuinely secondary or lengthy material.
- Keep heading names stable and descriptive so anchor links work.
- Use relative links for files inside the repository.
- Check every internal link, image path, external URL, and anchor when tools permit.

### Content density
- Prioritize information by reader need, not by implementation complexity.
- Avoid repeating installation steps in multiple sections.
- Do not list every source file. Explain only the modules that matter.
- Keep feature bullets independently understandable.
- Put caveats beside the affected instructions or feature.

## Quality checks

Before delivering the README, verify:

- [ ] The project name and summary match the actual project.
- [ ] Every feature claim is supported by evidence.
- [ ] Installation commands and paths are real.
- [ ] Supported platforms and versions are not overstated.
- [ ] Badges, links, images, and anchors are valid or clearly marked for verification.
- [ ] Code examples match the project's actual interfaces and conventions.
- [ ] Architecture diagrams reflect inspected code.
- [ ] Security and privacy statements are evidence-based.
- [ ] Experimental features and limitations are clearly identified.
- [ ] No secrets, private data, or credentials are exposed.
- [ ] Sections are not duplicated or included merely to fill a template.
- [ ] The README renders cleanly as GitHub-flavored Markdown.

If a check cannot be performed, state that it was not verified rather than implying success.

## Output behavior

When asked to create a README:
1. Inspect the project first.
2. Draft the complete `README.md`, not just an outline, unless the user asks for an outline.
3. Preserve existing accurate information and project conventions.
4. Do not overwrite an existing README without first inspecting it.
5. If important facts are missing, use clearly marked placeholders or ask only the essential question(s).
6. After writing, provide a concise summary of what was created and list any unresolved placeholders or checks.

When asked to improve an existing README:
1. Inspect the full existing README and relevant project files.
2. Preserve correct project-specific content.
3. Improve hierarchy, clarity, consistency, and completeness without inventing facts.
4. Return the complete revised README, not isolated snippets, unless the user asks otherwise.

## Final principle

The goal is not to make every README look identical. The goal is to reproduce the qualities of a strong technical open-source README: a polished first impression, a fast path to installation, scannable feature documentation, trustworthy technical detail, and deeper implementation context for contributors.
>>>>>>> 56c9f5d71d75a819792c140507b0df3c995f46de
