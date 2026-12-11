# First-publication checklist

Before making the repository public:

- [ ] Choose the repository name and confirm whether it should be public or private.
- [ ] Choose a license for GTA5Optimizer and add its full text as `LICENSE` (do not assume ragekit's MIT license applies to this project).
- [ ] Build the exact commit to be published on Windows with MSYS2 UCRT64.
- [ ] Test the GUI at 1366x768 and verify the taskbar does not cover the window.
- [ ] Test HI Cleaner preview and output on disposable copies of RPF archives.
- [ ] Test Texture Optimizer output and inspect the resulting archive in-game or with a trusted archive reader.
- [ ] Confirm the original archives remain unchanged and suffix naming works when output names already exist.
- [ ] Run `git status --short` and inspect every file before the first push.
- [ ] Confirm no game data, generated archives, `magic.dat`, key files, personal paths or compiled binaries are staged.

The repository intentionally does not include a `LICENSE` file until the project owner chooses one.
- [ ] Test All-in-One with YTD only, embedded YDR textures only, High-to-Medium only, and all three selected together.
- [ ] Test standalone `.ytd`/`.ydr` files and matching resources inside both top-level and nested RPF archives.
- [ ] Confirm High geometry is replaced by Medium while Medium/Low/VeryLow slots and LOD distances remain intact.
- [ ] Compare processed YDRs in OpenIV Model Viewer and in GTA V; inspect alpha/decal edges, normal maps, materials and distant LOD transitions.
- [ ] Confirm the All-in-One source and output folders are separate and no existing output file is overwritten.
