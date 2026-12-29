# Working on bsafe_filename

This is a Blood package (`package.blood` and `.blood` files). Read `.agents/skills/blood/SKILL.md` before you change Blood code. `blood guide list` shows the topics of the built-in guide.

Before you finish, run:

```sh
blood check --all-errors
blood lint
blood test
```

A Stop hook runs the same commands when `.blood` files have uncommitted changes. Blood 0.0.26 has no formatter, so match the code around your change.

- Do not commit symlinks. Blood refuses to install a package from a Git repository that contains one. That is why `CLAUDE.md` and `.claude/skills/blood/SKILL.md` are small files that point to the real ones.
- Write examples as tests in `examples/*_tests.blood`, each with its own namespace. A `main` that prints needs the `Stdio` capability, and then everyone who installs the library must grant it.
- `bsafe_filename_property_tests.blood` compares `clean` with a slow model of the README rules. Do not call library code from the model or from `broken_rule`, because then both can have the same mistake.
- `note_edges` lists the edges that the random cases must reach. Add the edges of a new rule or of a faster way there.
- If a property test fails, add its input as a normal test in `bsafe_filename_tests.blood`.
- If you change the behavior, update the doc comment of `clean` and the README.
- If you change `toolchain` in `package.blood`, add the new checksums to `.github/blood-checksums.txt` and run `blood pkg update`, because `verify` has the version of the compiler.
- After a change in `.github/`, run `actionlint` and `zizmor .github`.
- Do not push, tag or publish without approval from the maintainer.
