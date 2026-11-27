# Privacy policy

CODEOWNERS Guard collects nothing and sends nothing about you or your repository to its developer: no telemetry, no analytics, no crash reporting, no accounts and no tracking.

Last updated: 2026-11-27

This covers the GitHub Action, the command-line tool and its npm package (`codeowners-guard`). Guard runs where you run it, on your GitHub Actions runner or your own computer, and makes exactly one kind of network request: the `syntax` check, which asks GitHub what it reports about your CODEOWNERS file.

## What leaves your runner or computer

- **The `syntax` check.** When: the Action runs it by default, and the command-line tool runs it only when you include `syntax` in `--checks`. Goes to: GitHub's API, at the address in `GITHUB_API_URL` (`https://api.github.com` unless you use GitHub Enterprise Server), or, for the command-line tool, the address you pass with `--api-url`. Sends: one HTTPS request for GitHub's CODEOWNERS errors for the repository and ref being checked, with your token if you supplied one and the fixed User-Agent (the name a program gives the server) `codeowners-guard`, which carries no version number and no identifier. It does not send your CODEOWNERS file or any other file: GitHub checks the copy it already holds. Guard refuses redirects, so the request and its token reach only that address.

Like any internet request, it shows the runner's or your computer's IP address to GitHub, which handles it under its own terms. Guard makes no other connection.

## Your token

- The Action uses its `github-token` input, which defaults to the workflow's own `${{ github.token }}`. It masks the token in the workflow log and sends it only with the `syntax` check.
- The command-line tool reads a token only from the `GITHUB_TOKEN` or `GH_TOKEN` environment variable, never from its arguments, and sends it only with the `syntax` check.
- Neither prints nor saves the token.

## What stays where Guard runs

Guard keeps nothing: it has no cache, no settings file and no log of its own, and it never changes your repository's files. It reads your CODEOWNERS file and the list of tracked files from `git ls-files`.

- **The command-line tool** prints its report to your terminal, as text or, with `--format json`, as JSON, and nothing else.
- **The Action** reports through GitHub Actions: workflow annotations, a job summary, its log and four outputs (`valid`, `issue-count`, `error-count` and `warning-count`, all counts). Annotations and the summary list each finding's check, file path, line and message, and a message can quote your CODEOWNERS file, such as a pattern or an owner's name. GitHub stores all of this with the workflow run, under your repository's settings: anyone who can see the repository's Actions can see it, which on a public repository means anyone.

## The npm package

The npm package runs no install script, so installing it only downloads it. npm downloads it from the npm registry, which handles that under npm's own terms. The Action is downloaded from this repository by GitHub's runner when a workflow uses it, under GitHub's terms.

## Removing your data

Guard stores nothing of its own, so there is nothing of Guard's to remove. Its findings on GitHub live in your workflow runs: deleting a run removes its annotations, summary and log. To remove the command-line tool, uninstall the npm package.

## GDPR

In plain terms, for anyone who asks about the General Data Protection Regulation (GDPR):

- **Nothing is sent to the developer.** Neither the Action nor the command-line tool sends anything to the developer, so the developer receives no personal data through Guard and is not holding anything about you: there is nothing to request access to, correct, export or erase from the developer.
- **What the developer can see.** About how Guard is used, only aggregate counts (for example, how many times the npm package or a release file was downloaded) and, like anyone, the list GitHub publishes of public repositories whose workflows use the Action.
- **What Guard produces stays with you.** Its findings stay in your terminal or your own workflow runs, under your control (see [Removing your data](#removing-your-data)). Your CODEOWNERS file can hold personal data, such as GitHub usernames and email addresses: Guard reads it where it runs and sends none of it anywhere.
- **Where personal data can reach.** The only places personal data such as an IP address can reach are the services you use Guard with: GitHub (its runners, the `syntax` check, your workflow runs and downloading the Action) and npm's registry (installing the command-line tool).
- **Their terms.** Each acts under its own privacy terms, and a request about data they hold goes to them: see [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) and [npm's privacy notice](https://docs.npmjs.com/policies/privacy).
- **Your authority.** You can always contact your data protection authority.
- **Questions.** Privacy questions go to the public issue tracker, as under [Contact](#contact).

## Changes to this policy

This policy lives in the repository next to the code it describes and changes with it. The date at the top says when it last changed, and the git history of `PRIVACY.md` shows every earlier version.

## Contact

Questions about this policy go to the [issue tracker](https://github.com/rarepops/codeowners-guard/issues). Issues are public, so leave out tokens and anything private. To report a security problem, use private vulnerability reporting instead, as [SECURITY.md](SECURITY.md) describes.
