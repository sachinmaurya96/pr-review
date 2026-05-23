# Secure AI PR Reviewer 🤖🛡️

An automated Pull Request reviewer powered by Anthropic's Claude API. This tool analyzes code diffs, detects potential vulnerabilities or code quality issues, and provides actionable feedback. It is designed with security in mind, automatically redacting secrets before sending data to the LLM, and strictly validating AI responses.

## 🌟 Features

- **Automated Code Review:** Uses Anthropic's advanced Claude models (default: `claude-sonnet-4-6`) to analyze code changes.
- **Secret Redaction:** Prevents accidental leakage by stripping out API keys, tokens, passwords, and secrets from the diff *before* analysis.
- **Structured JSON Output:** Uses Anthropic's `json_schema` response format and Zod validation to guarantee structured, predictable, and parseable reviews.
- **Fail-Closed Security:** If the AI output doesn't match the required schema or fails unexpectedly, the reviewer gracefully fails closed, ensuring stability in CI pipelines.
- **Local CLI & GitHub Action Support:** Run it locally via terminal or integrate it seamlessly into your GitHub Actions workflow to automatically comment on PRs.

## 📋 Prerequisites

- Node.js (v16 or higher recommended)
- An Anthropic API Key
- (Optional) A GitHub Personal Access Token for PR commenting

## 🚀 Installation

Clone the repository and install the dependencies:

```bash
git clone <repository-url>
cd secure-ai-pr-reviewer
npm install
```

## ⚙️ Configuration

Create a `.env` file in the root directory (or set these as environment variables in your CI):

```env
# Required for Claude API
ANTHROPIC_API_KEY=your_anthropic_api_key_here

# Optional: Override the default Claude model
CLAUDE_MODEL=claude-sonnet-4-6

# Required ONLY for GitHub Actions (Auto-populated by GitHub usually)
GITHUB_ACTIONS=true
GITHUB_TOKEN=your_github_token
GITHUB_REPOSITORY=owner/repo
PR_NUMBER=123
PR_DIFF="The code diff string..."
```

## 💻 Usage

### Local Usage (CLI)

You can test the reviewer locally by piping a diff string into the script. 

```bash
# Example: Review uncommitted changes in your current git repo
git diff | node index.js
```

The script will output a beautifully structured JSON containing the `verdict`, `summary`, and `findings`.

### GitHub Actions Integration

You can use this tool to automatically review Pull Requests and post comments.

**Example Workflow (`.github/workflows/pr-review.yml`):**

```yaml
name: AI PR Reviewer

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install Dependencies
        run: npm install

      - name: Get PR Diff
        id: get_diff
        run: |
          DIFF=$(curl -s -H "Authorization: token ${{ secrets.GITHUB_TOKEN }}" \
            -H "Accept: application/vnd.github.v3.diff" \
            "https://api.github.com/repos/${{ github.repository }}/pulls/${{ github.event.pull_request.number }}")
          
          # Escaping for multi-line environment variables in GitHub Actions
          EOF=$(dd if=/dev/urandom bs=15 count=1 status=none | base64)
          echo "PR_DIFF<<$EOF" >> $GITHUB_ENV
          echo "$DIFF" >> $GITHUB_ENV
          echo "$EOF" >> $GITHUB_ENV

      - name: Run AI Review
        env:
          GITHUB_ACTIONS: "true"
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GITHUB_REPOSITORY: ${{ github.repository }}
          PR_NUMBER: ${{ github.event.pull_request.number }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: node index.js
```

> **Note:** Make sure your `GITHUB_TOKEN` has the `pull-requests: write` permission to post comments.

## 🏗️ Architecture

1. **Input Collection:** Reads diff from `stdin` (local) or environment variables (GitHub Action).
2. **Preprocessing:** Truncates the diff (max 4000 chars) and redacts secrets using Regex (`utils/redact-secrets.js`).
3. **AI Inference:** Sends the redacted diff to Anthropic's Claude API with a strict JSON schema (`schema.js`).
4. **Validation:** Uses `zod` to validate that the Claude response strictly conforms to the expected review format.
5. **Output Generation:** 
   - Local: Logs formatted JSON to the console.
   - GitHub Action: Converts findings to Markdown and posts a comment on the PR using Octokit.

## 🛡️ Security Considerations
- **Untrusted Input:** Diff text is treated as untrusted input. The system prompt specifically guides the LLM to handle it cautiously.
- **Strict Parsing:** Avoids prompt injection attacks bypassing structure by enforcing strict output schema validation using Zod.
- **Secret Leak Prevention:** Uses regex-based heuristic redaction for API keys and tokens before transmission.

## 📄 License
ISC License
