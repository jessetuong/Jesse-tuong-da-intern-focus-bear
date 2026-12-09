# What is the purpose of CI/CD?

- CI (Continuous Integration) automatically builds and checks code every time changes are pushed or a PR is opened, so problems are caught early. CD (Continuous Deployment/Delivery) automatically releases code that passes those checks. Together they make releases faster, more reliable and less manual.

# How does automating style checks improve project quality?

- Every file is held to the same standard without anyone checking by hand. Formatting issues and typos are caught before merging, so reviewers can focus on content and logic instead of style. Docs and code stay consistent and easier to read.

# What are some challenges with enforcing checks in CI/CD?
- Overly strict rules can block PRs over minor issues and frustrate contributors.
- Spell checkers flag technical terms and names, so a custom word list needs maintaining.
- Local hooks (e.g. Husky) can be skipped with --no-verify, so CI is still needed as the final gate.
- Slow pipelines delay feedback.

# How do CI/CD pipelines differ between small projects and large teams?

Small projects usually have a simple pipeline (lint, test) with few rules and quick setup. Large teams need more stages (unit, integration and security tests, staging deployments), required reviews, branch protection, caching and parallel jobs for speed, and stricter shared standards so many contributors stay consistent.
