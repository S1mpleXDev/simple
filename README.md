# SimpleX

Main project repository for the SimpleX static website and engineering workspaces.

## Project layout

- `Advertisement/` — Theos iOS Advertisement tweak, source, injection plist, build notes, and the single latest ARM64 `.dylib`.
- `Reverse Engine/` — reserved workspace for the mobile reverse-engineering project. It is intentionally empty apart from this note until its scope is planned.
- `Survey/` — existing static survey page.
- `x/` — existing static app landing page assets and pages.

## Advertisement build

The Advertisement build is **manual only**. Git pushes and website edits do not start Actions builds.

To build it, open **Actions → Build Advertisement (manual) → Run workflow**. The workflow compiles the tweak for ARM64 and, when its `update_latest` option is enabled, replaces `Advertisement/Advertisement.dylib` with the new build. Older dylib versions are not kept in the folder.

The project can also be built locally with Theos:

```sh
cd Advertisement
make clean all FINALPACKAGE=1
```
