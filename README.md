# Memer

Looks at your commit and roasts it via a Meme. Since it is also helpful it adds some information why you deserve this.

It internally uses [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli), so you need a GitHub account with Copilot (Copilot Free includes a monthly allowance).

![Looks like this](assets/screenshot.png)

## Usage

Basically you only need to checkout with ``fetch-depth: 0`` and call it

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
- uses: chris2k2/memer@v2
  env:
    COPILOT_GITHUB_TOKEN: ${{ secrets.COPILOT_GITHUB_TOKEN }}
```

`COPILOT_GITHUB_TOKEN` is a fine-grained personal access token of your own account with the account permission **Copilot Requests**.

If the token is missing or the allowance is used up, the action only prints a warning and your pipeline stays green.

## Migrating from v1

v1 uses OpenAI. For v2, replace the `OPENAI_API_KEY` secret with `COPILOT_GITHUB_TOKEN`.
