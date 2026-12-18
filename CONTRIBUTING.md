# Contributing

Every change comes in as a pull request and is reviewed before it lands. Nothing is pushed to `main` directly.

- **One change per pull request**, small and with a clear reason.
- **The skill describes the server as it is.** If a tool's behaviour changes, change the skill in the same pull
  request, and say how you checked it against `https://petnecto.com/mcp`.
- **No credentials, tokens, personal data or private URLs**, ever. CI scans every pull request for secrets.
- **Commit subjects** follow Conventional Commits: `type(scope): summary`, at most 72 characters.
- Check locally: `claude plugin validate . --strict`.
