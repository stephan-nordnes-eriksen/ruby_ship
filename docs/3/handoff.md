# Handoff: task 3

**Done:** The prose, the headings and the code block comments of README.md now follow the ASD-STE100 style. Commands, URLs and technical names are unchanged.

**Decisions**
- Four headings have new text, thus their anchors changed: Installation, Supplied versions of Ruby, How to build a different Ruby version, Build requirements. The "Questions..." heading is now a short heading and a sentence.
- The disabled Windows build command stays in its comment.

**Open problems**
- Two script names in the README were already wrong: `auto_relink_dylib.rb` and `ruby_ship_compiler`. The task said to keep technical names, thus a follow-up task corrects them.
- The style check was manual, without an STE checker or the STE dictionary.

**Note:** The worktree shows modified `.ri` files. They were modified before the work started, probably because of file names that differ only in letter case on macOS. Do not commit them.
