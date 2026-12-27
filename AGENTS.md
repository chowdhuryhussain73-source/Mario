# AGENTS.md — Mario Repository Rules

## Auto-Commit & Auto-Push

After completing any code, asset, or documentation modification inside `D:\Github\Mario`:

1. Ensure no secrets, tokens (`ghp_*`), keystores, `.env`, or build binaries (`.apk`/`.aab`) are staged.
2. Commit and push cleanly to `origin main`:
   ```powershell
   git add -A
   git commit -m "<type>: <short summary>"
   git push origin main
   ```
3. Report the commit hash and push status.
