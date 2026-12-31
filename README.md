# bsafe_filename

[![BloodPkg](https://bloodpkg.org/badge/ueberbrot/bsafe_filename.svg)](https://bloodpkg.org/pkg/ueberbrot/bsafe_filename/)

A Blood library that turns any text into one filename that is valid on Windows, Linux and macOS, for example a page title or a name from a user.

> [!WARNING]
> **Do not use `bsafe_filename` in production.**
>
> It is written in [Blood](https://github.com/anomalyco/blood), a new language that is not stable yet. The API can change without notice. Nobody has reviewed the security of Blood or `bsafe_filename`.

## Install

```sh
blood pkg add github:ueberBrot/bsafe_filename@v0.0.2
```

You need Blood 0.0.28. The library has no dependencies and needs no capabilities. It is tested on macOS and Linux. The Windows rules are not tested on Windows.

## Example

```blood
namespace examples.basic

test "name a download after its title" {
    assert bsafe_filename.clean("Q3 report: draft/final?.pdf")? == "Q3 report_ draft_final_.pdf"
    assert bsafe_filename.clean("a/b", replacement: "-")? == "a-b"
}

test "choose a name when nothing is left" {
    let name = bsafe_filename.clean("..") catch {
        bsafe_filename.Error.Empty => "unnamed",
        e => fail e,
    }
    assert name == "unnamed"
}
```

## Rules

```blood
pub fn clean(text: str, options: Options = .{}) -> str fails { Error }
```

| Option | Default | Meaning |
|---|---|---|
| `replacement` | `"_"` | Written in place of each forbidden character. Can be empty. |
| `max_bytes` | 255 | The longest result, in bytes of UTF-8. Filesystems can refuse a name of more than 255. |

`clean` applies these rules in order, on every system:

1. `replacement` replaces each forbidden character: `/ \ < > : " | ? *`, the control characters U+0000 to U+001F and U+007F to U+009F, and the Unicode noncharacters, such as U+FFFF.
2. Dots and spaces at the end are removed.
3. A name longer than `max_bytes` is cut between two code points. The last extension stays if it has no spaces, has at most 16 bytes with its dot, and leaves room for a part of the name. After the cut, rule 2 applies again.
4. A Windows device name gets a `_` in front, also with an extension: `nul.txt` becomes `_nul.txt`. The names are `CON`, `PRN`, `AUX`, `NUL`, `CONIN$`, `CONOUT$`, `CLOCK$`, `COM0` to `COM9`, `LPT0` to `LPT9`, and `COM` and `LPT` with `¹`, `²` or `³`. Case does not matter. If the name is now too long, rule 3 applies again.

A name that already follows the rules does not change.

## Errors

| Error | Cause |
|---|---|
| `Empty` | Nothing is left, for example of `..`. Choose a name yourself, as in the example. |
| `LimitTooSmall` | The first character does not fit in `max_bytes`. This cannot happen with 4 or more. |
| `InvalidReplacement` | `replacement` has a forbidden character. |

## Limits

- Two texts can give the same name: `a/b` and `a:b` both become `a_b`. If you must not overwrite a file, create it with an option that fails when the file exists.
- `clean` expects one filename, not a path. `../a/b` becomes `.._a_b`.
- The result can start with `.` or `-`, and it can have any extension: `.htaccess`, `-rf` and `setup.exe` stay as they are. It is not escaped for a shell, HTML or a URL.
- Invisible characters and characters that change the text direction stay, so a name can look different from what it is.
- macOS refuses characters that are newer than its Unicode version. `clean` does not detect them.
- macOS refuses a name in which one character has more than 31 combining marks, such as `a` with 32 accents. `clean` does not detect that either.
- Some filesystems allow less than 255 bytes, for example eCryptfs with about 143. On HFS+, a name with many accented letters can be too long, but 170 bytes always fit. Set `max_bytes` for them.
- Old Windows programs that use the ANSI functions can turn a character such as `／` (U+FF0F) into `/`.

## License

[ISC](LICENSE)
