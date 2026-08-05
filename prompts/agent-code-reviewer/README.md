# Agent Code Reviewer

Agent specialized in rigorous code review with a focus on security, performance, and development best practices.

## Usage

This prompt is used for automated code analysis in pull requests and code reviews, providing detailed feedback on multiple aspects of the code.

## Input Variables

- `code_diff` (required): Diff of the code to be reviewed
- `language` (optional): Programming language of the code
- `repo_rules` (optional): Repository-specific rules
- `security_level` (optional): Level of rigor in security analysis (standard/high)
- `review_focus` (optional): Specific focus of the review (general/security/performance)

## Where It Is Used

- CI/CD pipeline for automatic PR review
- Integration with GitHub Actions
- Command-line tool for developers
- Internal code review system

## Changelog

### v1.0.0 (2026-08-04)
- Initial implementation of the agent
- Support for security, performance, and quality analysis
- Basic test cases implemented
- Structured response format defined
