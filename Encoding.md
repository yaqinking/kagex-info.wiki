The kirikiri2 support

- Shift-JIS
- UTF-16 LE with BOM
- Your system locale encoding such as `GB2312` `BIG5` etc.

The kirikiriz add support to UTF-8.

### Convert encoding

#### Shift-JIS to UTF-16 LE

I recommend to use Notepad++ with AutoHotkey to convert encoding form Shift-JIS to UTF-16 LE with BOM, because `iconv` and `Perl` script will appear convert failed.

#### Shift-JIS/GB2312/UTF-16 LE to UTF-8

Can use these [perl scripts](https://github.com/yaqinking/scripts/tree/master/perl) to batch convert.

### Configure Notepad++ and AutoHotkey to batch convert

Please install Notepad++ and AutoHotkey first.

1. Open Notepad++, Find `Settings` `Shortcut mapper` `Main menu` `Convert to UCS-2 Little Endian` set keyboard shortcut to `Ctrl+Alt+3`.
2. Run this [autohotkey script](https://github.com/yaqinking/scripts/blob/master/autohotkey/batch_convert_encoding_in_notepad_plus_plus.ahk) press `Ctrl+Alt+v` input `the number of files` then click `OK` to start convert.
