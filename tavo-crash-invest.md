# Tavo StackOverflow investigation — 2026-11-21

User report: Tavo Android v1.12 displays `Chat generation failed inside Tavo`, `null`, `StackOverflowError`, `Stack Overflow` after a chat grows. Disabling regex restores generation. This is evidence of a regex-dependent failure, not proof of a token/context limit or a specific rule.

## Reproduction tests

Portable official Dart SDK 3.14.1, Windows x64, compiled native AOT executable. This is **not** the Android runtime embedded in Tavo v1.12. The APK's Dart version has not been identified. Tests call `RegExp.allMatches`, not Tavo's complete replacement/macro/history scheduler.

- `run.py`: 858 isolated rule/input probes against the local `[ST] Vexa v1.0 - Regex.json`, used by the Tavo conversion. Complete and unfinished states, 37,430–149,720 characters. Three probes exceeded the two-second wall-clock budget: Atlas - Select floor records (complete), 10a9 - Atlas - Unscaled Rooms (complete and unfinished), at factor 4. These are censored measurements, not StackOverflowError reproductions. Stop increasing input once timeout appears.
- `stages.cjs` / `run-stages.py`: capture each actual JS display pipeline intermediate input, then test its corresponding pattern in the native Dart probe. All 134 stages passed; largest input 322,462 characters. This checks matching only, not native replacement parity or complete generation.
- `growth.py`: four selected patterns with growing single-section padding, up to one million characters. 24 probes passed, including positive matches for Chekhov Clear Fired and Atlas Active Floor. Negative map/memory cases do not establish successful replacement behavior.

No probe reproduced StackOverflowError. No release/source pattern changed. Timing failures justify further investigation but do not establish the user's root cause. The raw fixture repetition is synthetic history and can create cross-block scans that the app may not perform.

## Next discriminating evidence

An affected chat export and exact imported regex ZIP/preset are needed to reproduce the failing input and establish asset identity. Reproduce separately with prompt-only versus display-only rules, then bisect within the implicated set in a copy of the chat. Preserve original chat and pack. Run the minimal failing pattern/input on Android v1.12 or matching Dart AOT runtime before declaring a fix.

Official runtime context: https://github.com/dart-lang/sdk/issues/48425 documents native AOT RegExp StackOverflowError with browser/JIT differences; it is a precedent, not proof that this particular failure is the same bug.

## Run

`sdk/dart-sdk/bin/dart.exe compile exe probe.dart -o probe.exe`, then `python run.py`. Each match runs in a disposable process with a hard parent-enforced timeout. `node stages.cjs` generates intermediates using the project's existing JavaScript trace implementation; then `python run-stages.py`. SDK downloaded from Google's official Dart archive; sdk-version.json records its version/revision.

Result files: results.json, stage-results.json, growth-results.json. Do not publish generated stage/task files: they contain preset content and belong with the private source.

## Reproduction and fix — 2026-11-21

Exact runtime identified: the Tavo v1.12 APK embeds Dart **3.11.5**. Replaying the supplied chat export and the released `Tavo.Vexa.v1.0.Regex.zip` under that SDK reproduces `StackOverflowError: Stack Overflow` in `_RegExp._ExecuteMatch` for two prompt rules on messages 11 and 19 (37,358 and 37,762 characters):

- `Chekhov - Clear Fired (depth 0)`
- `Chekhov - Cap Chamber`

Under Dart 3.14.1 the same inputs pass, which is why the earlier desktop probe missed it.

Cause: an unbounded lookbehind (`(?<= ... (?:(?!</tag>)[\s\S])* ... )`). Dart's native matcher recurses once per candidate start position, so depth grows with the distance from the beginning of the input to the anchor. Measured on the original rule: a 31,204-character prefix passes (14 ms); 32,688 overflows. `equiv.dart` adds replacement application so matches *and* output can be compared, not just match counts.

Fix in `internal-states/preset/preset.json` (source of truth) for three depth-0 prompt rules:

- `Chekhov - Clear Fired`: lookahead-only test (`</fired>` reached before any `<fired>`), no lookbehind.
- `Chekhov - Cap Chamber` / `Entity Memory - Cap Per Character`: dropped the ancestor lookbehind; the literal `<chamber>` / `<ent_mem>` anchor already restricts the match, since those tags exist only in their section.

Verification:

- `verify-candidates.py` + `candidate-verification.json`: 152 cases (every message, combined history, 32k/100k-padded, synthetic sections, structural edge cases) — identical matches and identical replacement output under Dart 3.14.1, no overflow under Dart 3.11.5.
- Full replay of the rebuilt `[Tavo] Vexa v1.0.zip` rules under Dart 3.11.5: 2,288 checks, zero failures on any per-message input (previously 6).
- `npm test` (29 tests) and `npm run check` pass; exported ST/Tavo/Lumi packs carry the new patterns.

Remaining, not fixed here: `10a2 - Atlas - Active Floor`, `10a14 - Atlas - Invalid Registry Text` and `10a15 - Atlas - Registry Text Fields` still use unbounded lookbehind and overflow on a single message of roughly 75,000 characters. Current messages are 33–37k, so they do not crash today. Fixing them changes rendered output and needs fixture/browser verification.

The Android emulator (`emulator-5580`) booted, but the fix was established at the engine level; no app-level import test was run.

