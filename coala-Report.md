# Initial findings

https://travis-ci.org/asrikanth27/interactive-coding-challenges

https://clbin.com/RciiE

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    | InvalidLinkBear, FilenameBear, coalaBear
| .yml  | LineLengthBear, YAMLLintBear
| .md   | LineLengthBear, MarkdownBear
| .cpp  | CPPCheckBear, CPPCleanBear, ClangComplexityBear, GNUIndentBear
| .py   | PycodestyleBear

Which file types are not supported?

None

Which file types had errors? ...

**.cpp, **.py, **.yml, **.md

## Errors

### InvalidLinkBear
.travis.yml
|   9| ••••cat•.coafile•|•curl•-F•'clbin=<-'•https://clbin.com•2>/dev/null;
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://clbin.com (HTTP Error: 404)

### PycodestyleBear

recursion_dynamic/grid_path/test_grid_path.py
|  24| ••••••••••••••••••••(5,•1),•(5,•2),•(6,•2),•
|    | [NORMAL] PycodestyleBear (W291):
|    | W291 trailing whitespace'

### LineLengthBear

CONTRIBUTING.md
|  53| Challenges•have•multiple•solutions.••If•adding•new•solutions•to•existing•challenges:
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (84 > 79)

### MarkdownBear

|  93|  93| ### Hints
|  94|  94| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.

### GNUIndentBear

|    | [NORMAL] GNUIndentBear:
|    | Indentation can be improved.
|----|    | /app/arrays_strings/reverse_string/reverse_string.cpp
|    |++++| /app/arrays_strings/reverse_string/reverse_string.cpp

### CPPCleanBear

|    | [NORMAL] CPPCleanBear:
|    | 'Reverse' not found in any directly #included header

## Auto-fixes
https://clbin.com/LMZH6

https://clbin.com/iagyB


https://github.com/asrikanth27/interactive-coding-challenges/blob/coala-ci-patches/sans-whitespace.diff

https://github.com/asrikanth27/interactive-coding-challenges/blob/coala-ci-patches/with-whitespace.diff