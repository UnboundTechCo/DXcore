# Plan

What is wrong or unfinished in this repository, the most urgent first. Last compared with the code on 28 December 2026.

**Keep it true.** You found a problem and don't fix it now: add it. You fixed one: delete it in the same commit. Then pass this page on to the central docs (`UnboundTechCo/docs`), as [AGENTS.md](../AGENTS.md) says.

**This repository is public.** A security problem never goes in here: it goes straight into the central docs, which are private.

## Open problems

| Problem | When | Who |
|---|---|---|
| [The stub no longer fits the app](#the-stub-no-longer-fits-the-app) | Later | a maintainer |
| [Every push to `main` tries to publish a release](#every-push-to-main-tries-to-publish-a-release) | Later | a maintainer |
| [No license for the stub](#no-license-for-the-stub) | Later | the owner |

**Now:** people, money or safety are at risk, or it is a quick check. **Next:** when somebody works here next. **Later:** nothing breaks without it.

### The stub no longer fits the app

The README offers a stub, so that people outside can build the app. It hasn't changed since October 2025, and the app of today calls a dozen functions it doesn't have, such as `startTunnel` and `login`. So the app doesn't build with it.

- **Where:** `DXcore/android`, `DXcore/ios`, and *DXcore Mock / Stub* in the [README](../README.md).
- **Fix:** Add the missing functions, with sample answers. Or take the stub out of the README: the one of defyxVPN already says that the app can't be built without the core.
- **Done when:** the app builds with the stub, or no page promises it.

### Every push to `main` tries to publish a release

The pipeline builds the stub, sets a tag and publishes a release, also when only a text changed. The pushes of December left none: the latest is r6, of 14 February 2026. So it probably fails.

- **Where:** `.github/workflows/mobile-build.yml`.
- **Fix:** Start it by hand only.
- **Done when:** a change of a text publishes nothing.

### No license for the stub

The README says that DXcore is proprietary, and offers the stub to other developers. Nothing says what they may do with it.

- **Where:** Root folder, *Legal Notice* in the README.
- **Fix:** Add a `LICENSE` for the stub, or say it in that section.
- **Done when:** either is there.
