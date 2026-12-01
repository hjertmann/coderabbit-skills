---
name: coderabbit-config
description: Create, update, validate, or migrate CodeRabbit repository configuration through the official CLI. Use for .coderabbit.yaml or .coderabbit.yml setup, schema V2 or V3 files, migrating to configuration V3, .coderabbit/ instruction and pre-merge check documents, review-style changes, path guidance, and configuration validation requests.
metadata:
  version: "0.2.0"
---

# CodeRabbit Configuration

Requires CLI config protocol v2, a Git working tree, and network access to the
current configuration schema. The CLI protocol is not the configuration schema
version: a file is schema V3 only when its top-level `version` is the number
`3`; a file without `version`, or with `version: 2`, is V2. A schema URL comment
or a `.coderabbit/` directory does not change the version. V3 applies only to a
root `.coderabbit.yaml`, `.coderabbit.yml` or `.coderabbit.config.ts` of a
GitHub Cloud repository reviewed by CodeRabbit Cloud; keep V2 elsewhere.
When the root configuration declares `version: 3`, create only V3 content:
V3 keys in that file, and `.coderabbit/` documents (at the root or in a
package directory) for instructions and checks. Never add V2 keys,
`reviews.path_instructions`, `pre_merge_checks`, or another configuration file.
For V3 keys, migration and `.coderabbit/` documents, read
[the V3 reference](references/v3.md).

Keep configuration generation, schema validation, previews, and repository writes
in the CLI. Do not edit repository YAML yourself, copy a schema, or implement a
fallback editor. The one exception is a V3 migration proposal, which you draft
in a temporary file and the CLI still validates and writes. `.coderabbit/`
documents are Markdown that you write only after approval. Configuration is local; it does not need CodeRabbit login or
start a review.

## Find the CLI and requested repository

Use the intended Git working tree for every invocation. Select the installed
workflow before looking for a standalone CLI:

- Packages without a managed runtime use the standalone CLI discovery below.
  A remote MCP connection does not provide a managed local runtime.
- For another installed package that explicitly declares a managed runtime,
  use its verified launcher and preparation instructions.
- For standalone installs, resolve an official installed `coderabbit` to a
  quoted canonical absolute path, checking PATH and the documented installer
  location `~/.local/bin/coderabbit` on macOS/Linux. Reject repository-local
  executables, aliases, and unknown wrappers. If the installation source is
  uncertain, ask the user to identify their installation. A source checkout's
  `cli.json` alone does not select a managed runtime.

The `<cli>` examples below mean that verified executable, not a literal command.

Check `<cli> --version`, `<cli> config --help`, and support for the needed
subcommands. CLI 0.9.3 supports this workflow. Missing commands or an unsupported
protocol require an upgrade. For a standalone CLI, follow the
[official installation instructions](https://docs.coderabbit.ai/cli) for its
actual installation method (for example, `brew upgrade coderabbit` for Homebrew).
For a managed runtime, update the plugin to a version with a compatible pinned
CLI and follow its preparation instructions; never run `<cli> update` on the
managed launcher. Do not install or upgrade without authorization. Preserve
permission and network errors as such; they do not prove an upgrade is needed.
After any upgrade, repeat trusted executable discovery and verification, then
recheck version and command support. Do not reuse the old canonical path: an
upgrade can replace a versioned installation directory or managed launcher.

## Validate only

Run `<cli> config validate --agent` for the repository configuration, or
`<cli> config validate <file> --agent` for the user's explicitly selected YAML
file. Require exit zero and `ok: true`; report the CLI's validation diagnostics
otherwise. Do not generate or apply changes for a validation-only request.
For V3, CLI validation covers the YAML file. Check each `.coderabbit/`
document against the front-matter rules in the V3 reference and report each
violation; hosted reviews reject the whole document set when one is invalid.

## Create or change review style

1. Run `<cli> config --agent`. Require exit zero, `ok: true`,
   `protocolVersion: 2`, `operation: inspect`, and `writable: true`. Preserve
   the returned repository root, target, and `baseHash` (`none` for a new file).
   Respect authority warnings, including TypeScript, remote configuration,
   symlinks, and multiple YAML files; do not delete or bypass them.
2. Run `<cli> config --agent --generate`. For a requested style, add
   `--profile chill` (Balanced), `--profile quiet` (Focused),
   `--profile assertive` (Thorough), or `--profile default` (remove the local
   style override). Without a profile, the CLI generates its baseline for a new
   file and preserves an existing file. Do not infer a style change from a
   general request to check configuration.
3. Require a successful protocol-v2 `operation: generate` response with the
   inspected target and base hash. Copy its exact `after` string into a temporary
   proposal file outside the repository; do not rewrite or extend that YAML.
   For a V3 target, require the proposal to keep `version: 3` and to use V3
   keys only, such as `reviews.behavior.profile`. A V2-shaped proposal for a
   V3 file is a CLI capability gap: report it and stop.
4. Preview with `<cli> config apply <proposal> --agent --dry-run --base <baseHash>`.
   Require exit zero and a successful protocol-v2 `operation: apply` result.
   If unchanged, re-inspect the same base hash and report that no save is needed.
   Otherwise show the returned before/after diff and obtain approval for it.
5. Save the same proposal with
   `<cli> config apply <proposal> --agent --yes --base <baseHash>`.
   Require a successful protocol-v2 result with `applied: true`. Re-inspect and
   verify the target and saved hash against the approved `proposedHash`, then
   report the local change. Remove your temporary proposal; preserve any
   CLI-reported recovery file.

On changed input, inspect and preview again instead of bypassing the base hash.
On schema, validation, permission, or network errors, report the diagnostic and
stop without an alternate writer. An interrupted save has an unknown outcome:
inspect the file before retrying or reporting success.

## Migrate to V3

Only migrate when the user asks and the repository qualifies. Follow the
migration steps in the V3 reference: record the V2 file, draft a sparse V3
proposal with mapped keys, preview and save it through `config apply` exactly
as in steps 4 and 5 above, and propose `.coderabbit/` documents for path
instructions and custom checks. Show each document and obtain approval before
writing it. List the V2 settings V3 drops or manages in the web app; never
drop one silently.

## Guided path settings

V3 has no `reviews.path_instructions`: write path guidance as
`.coderabbit/instructions/` documents (see the V3 reference) and do not use the
guided flow on a V3 file. For a V2 file and path-guidance requests, run `<cli> config --detailed` in an interactive
terminal to enter the manual review-style and path-guidance flow directly.
For general interactive setup, use `<cli> config` or `<cli> config --generate`.
Relay the CLI's actual prompts and preview, using settled user preferences and
asking for missing choices. Confirm the displayed changes only after approval.
If the host cannot interact with a terminal, give the user the exact command to
run in the selected repository and resume after they finish. Do not simulate the
wizard with piped answers. For settings the installed CLI cannot edit, explain
the capability gap instead of inventing flags or editing YAML yourself.

After a successful save, validate and inspect the resulting configuration.
Saving locally does not activate settings on hosted PR reviews. Commit, push,
dashboard changes, and running a review require their own user-requested scope.
