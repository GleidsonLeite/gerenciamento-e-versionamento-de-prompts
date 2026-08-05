# Agent Pull Request Creator

Agent specialized in creating professional and well-documented pull requests, following development team collaboration best practices.

## Usage

This prompt is used to automatically generate detailed and structured pull request descriptions, ensuring consistency and quality in documentation of code changes.

## Input Variables

- `changes_summary` (required): Summary of the implemented changes
- `files_changed` (optional): List of modified files
- `issue_number` (optional): Related issue number
- `branch_name` (optional): Name of the PR branch
- `breaking_changes` (optional): Indicates if there are breaking changes (Yes/No)
- `testing_done` (optional): Description of tests performed

## Where It Is Used

- Automation of PR creation via CLI
- Integration with GitHub/GitLab APIs
- Templates for developers
- CI/CD workflows
- Internal development tools

## Output Format

The agent generates a complete PR with:
- Title following conventions (feat:, fix:, refactor:, docs:)
- Structured description with clear sections
- Review checklist
- Links to related issues
- Testing instructions
- Alerts for breaking changes

## Changelog

### v1.0.0 (2026-08-04)
- Initial implementation of the agent
- Support for different PR types (feature, bugfix, refactor, docs)
- Complete template with all essential sections
- Test cases for validation
- Support for breaking changes and issue links
