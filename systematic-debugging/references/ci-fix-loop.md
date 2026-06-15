# CI Fix Loop: Iterative GitHub Actions Debugging

When a GitHub Actions CI workflow fails, DON'T guess. Follow this push→wait→logs→fix loop.

## The Loop

```
Push fix → wait ~30s → gh run list → gh run view --log-failed
    │                                              │
    └────────── if still failing, repeat ←─────────┘
                         │
                   if ✅ SUCCESS → done
```

## Step-by-Step Commands

### 1. Push the fix (via gh api when git push fails)

```bash
# If SSH/git push fails, use gh api with SHA
SHA=$(gh api repos/$OWNER/$REPO/contents/path/to/file?ref=$BRANCH --jq '.sha')
B64=$(base64 -w0 /tmp/fixed_file)
gh api repos/$OWNER/$REPO/contents/path/to/file \
  -X PUT \
  -f message="fix: ..." \
  -f content="$B64" \
  -f branch="$BRANCH" \
  -f sha="$SHA"
```

**PITFALL:** 6 separate `gh api` calls for 6 files create 6 SIBLING commits (same parent), not a linear chain. Each only contains ONE file change. CI only tests the latest. Solution: bundle all changes in ONE call, or use git push with proper auth.

### 2. Wait for CI

```bash
sleep 30  # GitHub Actions takes ~5-15s to start
gh run list --repo $OWNER/$REPO --limit 1
```

### 3. Read only the FAILURE logs

```bash
gh run view $RUN_ID --repo $OWNER/$REPO --log-failed 2>&1 | tail -60
```

### 4. Extract missing dependencies

```bash
gh run view $RUN_ID --repo $OWNER/$REPO --log-failed 2>&1 \
  | grep "ModuleNotFoundError: No module named" \
  | sed "s/.*No module named '\([^']*\)'.*/\1/" | sort -u
```

**Example output:** `pytz`, `sklearn`, `watchdog` → add all three to requirements.txt.

### 5. Verify resolution

```bash
# Get the summary line
gh run view $RUN_ID --repo $OWNER/$REPO --log 2>&1 \
  | grep -E "passed|failed|error" | tail -3
# Example: "464 passed, 79 skipped, 23 failed"
```

## Common Failure Patterns

| Symptom | Root Cause | Fix |
|---------|-----------|-----|
| `pytest: command not found` | pytest not in requirements | Add `pytest>=7.0` to requirements.txt |
| `ModuleNotFoundError: No module named 'X'` | Missing dependency | Add to requirements.txt |
| `ImportError` during collection | External module (not in repo) | Add `pytest.importorskip("module")` |
| `pip install` takes 10+ minutes | Large package building from source (scikit-learn) | Wait it out or use pre-built wheels |

## False-Positive Management in CI Logs

When a security scanner flags something in CI:
1. **Don't assume it's real.** Check the actual code.
2. `os.environ["TELEGRAM_BOT_TOKEN"]` is NOT a hardcoded secret — it reads from env.
3. `0.0.0.0` in a web server bind is NOT a leaked IP.
4. `8.8.8.8` in a ping test is NOT a leaked IP.
5. `search_token` as a SQL search parameter is NOT an auth token.

**Rule:** ALWAYS read the surrounding 3 lines of code before reporting a security finding.

## Batch File Pushes via execute_code (Avoid Sibling Commits)

When pushing multiple files, use `execute_code` to batch them in a single Python run — avoids sibling commits:

```python
import subprocess, base64, json

files = [
    ("path/to/file1.py", "fix: description"),
    ("path/to/file2.py", "fix: description"),
]
for fname, msg in files:
    with open(f"/tmp/repo/{fname}") as f:
        content = f.read()
    b64 = base64.b64encode(content.encode()).decode()
    sha = subprocess.run(
        ["gh", "api", f"repos/O/REPO/contents/{fname}?ref=BRANCH", "--jq", ".sha"],
        capture_output=True, text=True, timeout=10
    ).stdout.strip()
    payload_dict = {"message": msg, "content": b64, "branch": "BRANCH"}
    if sha: payload_dict["sha"] = sha
    payload = json.dumps(payload_dict)
    result = subprocess.run(
        ["gh", "api", f"repos/O/REPO/contents/{fname}", "-X", "PUT", "--input", "-"],
        input=payload, capture_output=True, text=True, timeout=10
    )
```

**Pattern:** Each file gets its own commit with correct SHA. Files are committed sequentially, not as siblings.

## CI Speed Optimization

### pip Caching (saves 5-10 min for scikit-learn)

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.cache/pip
    key: pip-${{ runner.os }}-${{ matrix.python-version }}-${{ hashFiles('requirements.txt') }}
```

### For repos WITHOUT tests: use py_compile instead of pytest

```yaml
- run: python -m py_compile *.py  # instant, no deps needed
```

## Test Data Pattern: skip tests when fixture files missing

When tests depend on data files (CSV, parquet) not in the repo:

```python
import os, pytest

def _has_calendar():
    path = os.path.join(os.path.dirname(__file__), "..", "data", "economic_calendar.csv")
    return os.path.exists(path)

_needs_calendar = pytest.mark.skipif(not _has_calendar(), reason="CSV not available")

@_needs_calendar
def test_nfp_window_blocked(): ...
```

## File Deletion via gh api

```bash
SHA=$(gh api repos/O/REPO/contents/path/to/file?ref=BRANCH --jq '.sha')
gh api repos/O/REPO/contents/path/to/file -X DELETE \
  -f message="refactor: remove old file" \
  -f sha="$SHA" -f branch="BRANCH"
```

## The 3-Attempt Rule

If CI keeps failing after 3 fix attempts:
1. **STOP.** Don't push a 4th fix.
2. Question: Is the CI configuration itself wrong? (Python version, OS, missing system deps)
3. Question: Are there architectural dependencies (external repos, private packages) that can't be installed in CI?
4. Discuss with user before more attempts.
