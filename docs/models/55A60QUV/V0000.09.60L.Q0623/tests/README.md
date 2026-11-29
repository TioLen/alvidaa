# Tests and diagnostics — 55A6NV / 55A60QUV

This folder collects model-specific test material and diagnostic snapshots for
Hisense 55A6NV / platform model 55A60QUV, firmware
`V0000.09.60L.Q0623`.

## Layout

- [`diagnostics/launcher/`](./diagnostics/launcher/) contains the former
  `launcher/diag-*` pages and their companion JavaScript modules. The module
  source files are archived here. The live Alvidaa server serves only
  `launcher/`, so these archived pages do not open from the server under their
  new path unless a dedicated, restricted route is added.
- [`diagnostics/tools/`](./diagnostics/tools/) contains the host-side status
  check and server watcher.
- [`legacy/`](./legacy/) contains older traversal, root-hook, and package
  experiments. These are archived records, not the current installation
  procedure. In particular, do not run `legacy/launcher/hookinstall-55a60quv.html.disabled`:
  it belongs to the old `/var/local/otaTest.sh` approach, which this firmware
  mounts `noexec` and the current findings reject.
- [`results/`](./results/) contains a dated snapshot of the diagnostic report
  and the earlier Lane 1 verification output.

Some diagnostic pages only read state; others stage temporary FaaS modules,
write probe files, or invoke package operations. Review a page and its paired
module before running it. Do not copy them back into the served `launcher/`
directory and open them without reviewing their actions. The current Lane 2 installation procedure remains in
[`tools/a6nv/README.md`](../../../../../tools/a6nv/README.md), with the
model-specific evidence in
[`findings/06-lane2-root-ssh.md`](../findings/06-lane2-root-ssh.md).
The archived `diag-superwatch-82-83.html` page refers to a companion
`diag-sw82-83.js` that was not present in the workspace; treat that probe as
incomplete.

## Why this is `tests/`, not `source/`

The repository uses `source/` for sanitized notes or materials derived from
upstream/vendor code. These files are locally authored probes, test helpers,
and their outputs, so `tests/` describes them more accurately. The model's
conclusions and measured outcomes stay in `findings/`.

The live server still appends to `server/probe-report.json`; it remains at that
path so `/api/probe` continues to work. The copy in `results/` is the archived
snapshot. The session transcript and deployable packages were not moved here.
