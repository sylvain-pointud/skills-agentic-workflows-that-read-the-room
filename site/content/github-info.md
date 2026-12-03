# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Recent updates worth watching

Summaries of recent official GitHub updates. Check each source for full details.

### GitHub Changelog

- **`pull_request_target` blocked by default from December 2.** If your Actions workflows rely on `pull_request_target`, review them now. Source: [GitHub Changelog](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/).
- **Secret scanning now detects secrets in GitHub Actions workflow logs.** A good reminder to keep credentials out of build output. Source: [GitHub Changelog](https://github.blog/changelog/2026-11-09-secret-scanning-detects-secrets-in-github-actions-workflow-logs/).
- **GitHub Copilot in Slack and Teams is generally available.** Bring Copilot into the chat tools your team already uses. Source: [GitHub Changelog](https://github.blog/changelog/2026-11-06-github-copilot-in-slack-and-teams-is-generally-available/).
- **New pull request overview page in public preview.** A new way to scan a pull request at a glance. Source: [GitHub Changelog](https://github.blog/changelog/2026-11-05-new-pull-request-overview-page-in-public-preview/).
- **Issue types and fields are available for personal accounts.** Structure your own issues without needing an organization. Source: [GitHub Changelog](https://github.blog/changelog/2026-11-11-issue-types-and-fields-are-available-for-personal-accounts/).

### GitHub Blog

- [How AI code generation works](https://github.blog/ai-and-ml/generative-ai/how-ai-code-generation-works/): a primer on what happens behind Copilot-style suggestions.
- [How we use GitHub to be more productive, collaborative, and secure](https://github.blog/engineering/how-we-use-github-to-be-more-productive-collaborative-and-secure/): GitHub's own collaboration practices.

### Awesome Copilot agentic workflows

Examples from the [Awesome Copilot workflows collection](https://github.com/github/awesome-copilot/tree/main/workflows):

- **Daily Issues Report**: summarizes open issues and recent activity as a GitHub issue each weekday.
- **Weekly Comment Sync**: finds stale code comments or README snippets and opens a draft pull request with text-only fixes.
- **Relevance Check**: a slash command that evaluates whether an issue or pull request is still relevant.
