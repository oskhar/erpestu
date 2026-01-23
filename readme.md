🚀 init-repo-template

A professional, opinionated GitHub repository template designed to boost consistency, collaboration, and scalability.

📦 Purpose: A ready-to-clone setup for teams and developers who prioritize code quality, clarity, and a standardized developer experience.

📖 Read the philosophy behind this template on Dev.to

🔥 Why Use This Template?

This repository solves common friction points in project management, such as inconsistent commit messages and undocumented workflows.

✅ Plug & Play — Clone, customize, and start coding immediately.

✅ Collaboration First — Includes a comprehensive collaboration_guide.md and interactive commit flows.

✅ Language Agnostic — Zero dependency on Node.js runtime for the project itself; works for any stack.

✨ Key Features

Feature

Description

📄 Commitizen Config

Pre-configured .czrc for standardized, semantic commit messages.

🧭 Collaboration Guide

A ready-to-use manual for branching, PRs, and reviews.

📝 Semantic Versioning

Enforces Conventional Commits for automated changelogs.

🛠️ GitHub Ready

Structured specifically for optimal GitHub integration.

🧑‍💻 Getting Started

Follow these steps to bootstrap your new project:

1. Clone & Rename

Clone this template and rename the directory to your project name.

git clone [https://github.com/your-username/init-repo-template.git](https://github.com/your-username/init-repo-template.git) your-project-name
cd your-project-name

2. Initialize Git

Reset the git history to start fresh.

rm -rf .git # Remove the template's git history
git init # Initialize your own
git remote add origin <your-new-repo-url>

3. Setup Tooling

Install the global commit utilities (optional but recommended for the interactive experience).

npm install -g commitizen cz-git

# or

npm install -g commitizen cz-conventional-changelog

🧠 Workflow & Configuration

The .czrc Configuration

This template uses Commitizen config to ensure a clean Git history. This enables:

Automated changelog generation.

Easier debugging and history search.

Clear communication of changes.

How to Commit

Instead of git commit, use the following command to trigger the interactive prompt:

git add .
git cz

Simply follow the instructions in the terminal to classify your changes (feat, fix, docs, etc.).

🤝 Collaboration Guidelines

To maintain repository health, please adhere to the collaboration_guide.md.

Quick Rules:

⛔ Never push directly to main (unless initial setup).

🔀 Create feature branches for all changes.

👀 Review the Collaboration Guide before opening your first PR.

💡 Recommended Use Cases

Open Source: Standardizing contributions from the community.

Enterprise: Internal company boilerplates.

Monorepos: Bootstrapping complex structures.

Education: Teaching best practices for Git flow.

📬 Support & License

Questions? Feel free to open an issue or start a discussion.

License: MIT © — Modify and distribute freely.

Pro Tip: Try running git cz immediately after cloning to experience the structured workflow. 💡
