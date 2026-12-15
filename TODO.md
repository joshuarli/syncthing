Prefix: SYNC
Next: 2
### SYNC-1 · P3 · Terminal version output omits the owned maintainer footer

- **Area:** Owned-tool CLI
- **Where:** `cmd/syncthing/help_footer_test.go`; `cmd/syncthing/main.go`; `ba3eed784d85`; https://github.com/joshuarli/usr/blob/d90ae42ca55055ff4a665b861168ac77ee87feb9/dotfiles/base/.agents/standards/design-cli.md#owned-tools
- **Problem:** The provenance-verified macOS installation returned success for `syncthing --version` with stdout on a pseudoterminal. Its version response lacked the exact owned maintainer line. The redirected response also had no footer. Terminal version output is a support discovery path.
- **Recommendation:** Add the same maintainer footer once to both existing `--version` and `version` responses on a terminal. Preserve the existing redirected and structured version formats. Keep `-v` as an alias only where it already means version, and preserve verbose or other meanings elsewhere. Test both forms on a PTY and under capture.
- **Fix with:** none
- **Effort:** S
