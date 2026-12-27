# ts-blood

C-backed multi-language [tree-sitter](https://tree-sitter.github.io/) bindings and incremental syntax runtime for Blood.

## Features

- **Dynamic grammar loading (`Grammar.open`)**: loads any compiled tree-sitter grammar shared library (`tree_sitter_<lang>`) including languages with C external scanners (Blood, Rust, Swift, Python, TypeScript, Bash, etc.).
- **O(edit) incremental updates (`Grammar.splice_with`)**: splices only the edited byte range into the held source buffer in place — no full-file copying, diffing, or point scanning on keystrokes.
- **Reusable cursors & buffers (`Held.captures_into`, `Grammar.update_with`)**: avoids per-keystroke allocations on both the Blood and C sides.
- **Non-blocking background parsing**: edits that exceed the millisecond budget move cleanly to a background thread (`Touched.late`) while rolling back the held buffer until completion.
- **Multi-threaded declaration indexer (`Crew`)**: parses project files across worker threads using a thread-local `mmap` bump arena and a stripped `decl.*`-only compiled query (`ts_query_disable_pattern`).

## Usage

```blood
Package {
    name: "my_app"
    version: "0.1.0"
    deps: [
        Dep { name: "ts", source: .Git { url: "https://github.com/uhvesta/ts-blood.git", rev: "<rev>" }, allow_ffi: true }
    ]
}
```
