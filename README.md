ROLE
You are working in the trade_e2e repo (Windows, Git Bash, Node >= 22.18).
Goal: every Playwright MCP server in this repo must run on the Playwright
that is already installed, @playwright/test 1.65.2. No second Playwright
version, no separate @playwright/mcp package.

KNOWN FACTS (verify, don't assume)
- package.json devDependencies: "@playwright/test": "1.65.2",
  "@playwright/mcp": "0.0.86", "pwx": "file:vendor/pwx-0.1.1.tgz".
- @playwright/mcp 0.0.86 hard-pins playwright 1.66.0-alpha, so it does not
  match 1.65.2.
- Playwright 1.65.2 ships both servers built in:
    npx playwright mcp                    (browser MCP)
    npx playwright run-test-mcp-server    (test-runner MCP for agents)
- pwx is our own local PII-masking stdio proxy. Source: mcp/pwx-main.
  It is consumed from vendor/pwx-<version>.tgz.
- .vscode/mcp.json runs pwx twice: "playwright-test" (pwx agents) and
  "playwright-browser" (pwx proxy --browser=chromium --isolated --caps=...).

STEP 1 - INSPECT, CHANGE NOTHING
1. Read mcp/pwx-main (src, bin, scripts, tests) and find exactly which
   upstream process "agents" and "proxy" spawn and how the path is resolved.
2. Find how dist/ is produced (src is .ts, mcp.json runs dist/cli.js).
3. Run: npm ls playwright playwright-core @playwright/test @playwright/mcp
4. Run: npx playwright mcp --help   and
        npx playwright run-test-mcp-server --help
5. Report findings in 5-10 lines before editing. If pwx does NOT depend on
   @playwright/mcp at runtime, say so and skip to step 3.

STEP 2 - FIX pwx
1. Both commands must spawn the bundled server from the host project:
   process.execPath + <PWX_PROJECT_DIR>/node_modules/@playwright/test/cli.js
   + "mcp" (proxy) or "run-test-mcp-server" (agents), forwarding all args.
   Resolve the project dir from PWX_PROJECT_DIR, fall back to process.cwd().
   Use path.join, no hard-coded separators, no npx, no shell: true.
2. Remove every import/resolve of @playwright/mcp.
3. On startup read the installed @playwright/test version. If it is missing,
   exit with a clear error on stderr. Never write logs to stdout (stdout is
   the MCP channel).
4. Keep the PII-masking behaviour byte-for-byte the same. Do not weaken or
   bypass it.
5. Compare the --caps in mcp.json with what 1.65.2 --help accepts. If a cap
   is not supported, do not drop it silently: list it in the report and
   propose the corrected line.
6. Add or update tests in mcp/pwx-main/tests for the new resolution logic,
   then run the pwx test script.

STEP 3 - REPACKAGE AND CLEAN
1. Bump pwx version to 0.1.2, build, npm pack, put the tgz in vendor/,
   delete the old tgz, update the "pwx" line in the root package.json.
2. npm rm @playwright/mcp
3. Keep "@playwright/test": "1.65.2" exact (no ^ or ~).
4. npm install, then npm ls playwright playwright-core
   Expected: exactly one version, 1.65.2. If not, find who pulls the other
   one and report it.

STEP 4 - VERIFY
1. For each of the two pwx servers, start it with the exact command, cwd
   and env from .vscode/mcp.json, send MCP "initialize" then "tools/list"
   over stdio, and print the tool count. Both must answer without errors.
2. npx playwright test --list must still work (list only).

HARD LIMITS
- Do not upgrade or downgrade Playwright. Do not run npx playwright install.
- Do not run real tests against any environment.
- Do not touch test files, playwright configs, or the "dbank-qa" server.
- Do not change server names in .vscode/mcp.json; change args only if
  step 2.5 requires it.
- If any assumption above turns out wrong, stop and ask instead of guessing.

FINAL OUTPUT
1. Files changed, one line each.
2. Output of npm ls and the two tools/list counts.
3. A short "MCP setup" section for the team README: what runs, on which
   Playwright version, and the 3 commands a teammate runs after git pull.