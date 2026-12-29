# FREE SAMPLE — AUTONOMOUS AGENT FIELD MANUAL

A standalone historical technical sample from IronVision Nexus. This sample is free; it is not the Sovereign Node Blueprint paid download, nor an offer for an unverified Agent Mega-Pack.

## 1. Quoted heredocs

When creating a source file from a shell script, an unquoted heredoc can expand variables, command substitutions and backticks before the file is written. That can alter the intended source. Quote the delimiter when the file content must remain literal.

```bash
cat > agent.js <<'JSEOF'
const t = `tick ${Date.now()}`;
JSEOF
```

Choose a delimiter that does not appear alone on a line inside the body. Check the resulting file and syntax before launching it. If substitution is intentional, handle it deliberately rather than relying on accidental expansion.

## 2. Termux ground rules

- Use a private, writable workspace under your app home; check the installed temporary directory with `printf '%s\n' "$TMPDIR"` rather than assuming Linux paths exist.
- Confirm dependencies and their versions before running scripts. Python's standard library can parse JSON without requiring a separate CLI utility.
- Android may suspend or terminate background processes. Test recovery and investigate repeated failure instead of blindly restarting services.
- Modern Node versions may expose global `fetch`; confirm the runtime version and handle timeouts, errors and retries explicitly.
- Keep credentials and customer data out of source files and public logs.

For project information and the current separate Sovereign Node Blueprint listing, see the [IronVision Nexus profile](https://github.com/samhiotisiddn-jpg).
