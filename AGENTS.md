# Working on bsafe_filename

Read `.agents/skills/blood/SKILL.md` before you change Blood code.

Do not commit symlinks. Blood refuses to install a package from a Git repository that contains one.

If users can notice your change, add a file for it: `toetag add --bump patch --message "What changed."` If they can't, add none.

Do not edit the version or `CHANGELOG.md` by hand. `toetag version` writes them.
