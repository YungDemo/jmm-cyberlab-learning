# Contributing and content guidelines

This repository is a personal learning portfolio. Contributions, corrections, and suggestions should make the material safer, clearer, more accurate, or easier to reproduce.

## Adding or updating material

1. Put the material in the closest existing numbered section; avoid creating a new top-level area unless the subject genuinely does not fit.
2. Use descriptive lowercase `kebab-case` names for new folders and files. Preserve official product names and acronyms when that makes them easier to recognize.
3. Add a short README to a substantial new topic folder. State its purpose, contents, prerequisites, and a useful next step.
4. For a lab or investigation, record scope, environment, steps, sanitized observations, analysis, outcome, and references. Start from `00-ABOUT/templates/lab-writeup-template.md`.
5. Cross-link useful work from the section README, project index, or career evidence index instead of copying the same content into several places.

## Quality checklist

- Is the explanation in your own words and technically accurate?
- Can a reader understand the goal, prerequisites, and safe scope?
- Are commands, queries, screenshots, and outputs explained and sanitized?
- Are claims supported by reliable references and dates where details may change?
- Are spelling, Markdown headings, links, and filenames consistent?
- Is the content accessible without relying only on color or an image?

## Safety, privacy, and licensing

- Only document testing performed on systems you own or are explicitly authorized to assess. Keep offensive exercises within isolated labs or approved training environments.
- Do not include real credentials, API keys, tokens, personal information, private customer data, or sensitive infrastructure details. Revoke exposed secrets immediately; deleting a file in a later commit does not erase it from history.
- Do not upload disk images, memory dumps, packet captures, malware samples, or other raw evidence unless you have the right to redistribute them and have removed sensitive data. Prefer small synthetic or publicly licensed samples.
- Respect copyright, dataset licenses, platform rules, and the repository license. Attribute external material and link to its source; do not copy proprietary course content.
- Avoid instructions or examples that facilitate unauthorized access or harm. Keep demonstrations proportionate, controlled, and focused on learning or defense.

## Pull requests

For proposed changes, describe what changed, why it belongs in the repository, how you checked it, and any safety or licensing considerations. Include screenshots only when they materially help, and sanitize them first.
