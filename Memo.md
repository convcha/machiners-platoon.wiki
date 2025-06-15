```
✅ GitHub Actions Workflows Created:

  - Product Manager Bot - Enhances issues with detailed requirements
  - System Architect Bot - Provides technical planning for complex features
  - Engineer Bot - Implements features and creates pull requests
  - Architect Review Bot - Reviews PRs with up to 3 automated cycles
  - Engineer Fixes Bot - Addresses PR feedback automatically

  ✅ Custom Action Created:

  - Claude Result Tracker - Tracks AI execution costs and usage

  🔧 Required Setup:

  To activate these workflows, you need to configure:

  1. Repository Settings:
    - Go to Settings → Actions → General
    - Enable "Allow GitHub Actions to create and approve pull requests"
  2. Required Secrets:
    - ANTHROPIC_API_KEY - Your Anthropic API key
    - GH_PERSONAL_ACCESS_TOKEN - GitHub personal access token with repo permissions

  🚀 How to Use:

  1. Create or find an issue you want to implement
  2. Add the label "🤖 Machiners Platoon" to the issue
  3. The Product Manager Bot will enhance it with requirements
  4. Based on complexity, it will trigger either the System Architect or Engineer Bot
  5. The full automation pipeline will run until completion

  The workflows are specifically adapted for your Rust project with proper Rust toolchain setup, cargo commands, and
  Rust-specific quality checks.
```

![CleanShot 2025-06-16 at 01 19 05@2x](https://github.com/user-attachments/assets/848fb9b2-72ca-4ee8-bd80-5e6f45b28d61)
