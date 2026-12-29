# bsafe_filename

A Blood library that turns any text into one filename that is valid on Windows, Linux and macOS. Use it for names that come from users, page titles or other systems. The result does not depend on the system that runs the code.

## Install

```sh
blood pkg add github:ueberBrot/bsafe_filename@v0.1.0
```

The library needs no capabilities and has no dependencies. It is tested with Blood 0.0.26 on macOS and Linux. The Windows rules come from the Blood compiler and [Microsoft's documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file) and are not tested on Windows.

## Example

This is [`examples/basic_tests.blood`](examples/basic_tests.blood).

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

## Behavior

```blood
pub fn clean(text: str, options: Options = .{}) -> str fails { Error }
```

`clean` applies these rules in order:

1. `replacement` replaces each forbidden character. The default is `_`, and it can be empty. Forbidden are `/ \ < > : " | ? *`, the control characters U+0000 to U+001F and U+007F to U+009F, and the Unicode noncharacters, such as U+FFFF. macOS refuses noncharacters.
2. Dots and spaces at the end are removed.
3. A name longer than `max_bytes` is cut. The default is 255 bytes of UTF-8. The cut never splits a code point. The last extension stays if it has no spaces, has at most 16 bytes with its dot, and leaves room for a part of the name. After the cut, rule 2 applies again.
4. A Windows device name gets a `_` in front, also if it has an extension: `nul.txt` becomes `_nul.txt`. The names are those that the Blood compiler reserves: `CON`, `PRN`, `AUX`, `NUL`, `CONIN$`, `CONOUT$`, `CLOCK$`, `COM0` to `COM9`, `LPT0` to `LPT9`, and the `COM` and `LPT` names with `¹`, `²` or `³`. Case does not matter. If the name is now too long, rule 3 applies again.

`clean` has three errors. Print one to see how to fix it.

- `Error.Empty`: nothing is left. Examples are an empty text, `..`, or a cut that leaves only dots and spaces. The library does not choose a name for you.
- `Error.LimitTooSmall`: the first character does not fit in `max_bytes`. This can't happen if `max_bytes` is 4 or more.
- `Error.InvalidReplacement`: `replacement` contains a forbidden character. This fails even if the text needs no replacement.

If you clean a result again with the same options, it does not change. A name that already follows the rules also stays the same. So a name follows the rules if `clean` returns it unchanged, and breaks them if `clean` changes it, or if it fails with `Error.Empty` or `Error.LimitTooSmall`.

## Limits

- Two texts can give the same name: `a/b` and `a:b` both become `a_b`. Different names can also be the same file, for example `A.txt` and `a.txt` on a filesystem that ignores case. If you must not overwrite a file, create it with an option that fails when the file exists.
- `clean` expects one filename, not a path. `../a/b` becomes `.._a_b`. To build a path, clean each part.
- The result can start with `.` or `-`, and the extension can be any type: `.htaccess`, `-rf` and `setup.exe` stay as they are. The result is not escaped for a shell, HTML or a URL.
- Invisible characters and characters that change the text direction stay. A name can look different from what it is.
- An emoji or an accented letter can consist of several code points. The cut can remove some of them.
- macOS refuses characters that are newer than its Unicode version. `clean` does not detect them.
- `clean` replaces all forbidden characters before it cuts the name. The memory it needs grows with the length of the text times the length of `replacement`. Limit the length of untrusted text if `replacement` is long.
- Some filesystems allow less than 255 bytes, for example eCryptfs with about 143. HFS+ counts most accented letters as two or more units, so a name with many of them can be too long. Set `max_bytes` for them. The length of the whole path is not checked.
- Windows programs that use the old ANSI functions can turn a character such as `／` (U+FF0F) into `/`. The result is safe only for programs that use the Unicode functions.

## License

[ISC](LICENSE)
