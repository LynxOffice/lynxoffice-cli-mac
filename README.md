# LynxOffice Command Line for Mac

LynxOffice offers a command-line tool for automating document work from Terminal or scripts on your Mac. The `lynxoffice` command can query spreadsheets, review Word documents, read PowerPoint slide text, compare documents, and inspect or process PDFs. The CLI runs locally and can work while the LynxOffice app is closed.

## Install

The CLI requires macOS 14 or later on Apple silicon or Intel.

~~~bash
brew install lynxoffice/tap/lynxoffice
lynxoffice help
~~~

[GitHub Releases](https://github.com/LynxOffice/lynxoffice-cli-mac/releases) includes signed, notarized builds and SHA-256 checksum files.

## Commands

| Task | Commands |
| --- | --- |
| Spreadsheets | `formula` evaluates a formula using supplied JSON data. `query` prints a cell range from an `.xlsx` file. `save` writes sheets into an existing `.xlsx`. |
| Word | `word` reads metadata, body text, or structured JSON. `comments` lists or updates comments. `revisions` lists, accepts, or rejects tracked changes. |
| PowerPoint | `slides` reads slide titles and text or writes slides to an existing `.pptx`. |
| PDF | `pdf info` shows page and character counts and whether text is present. `pdf merge`, `pdf split`, and `pdf protect` combine, split, or password-protect PDFs. |
| Other document tasks | `load` inspects supported Office files. `compare` compares supported documents or PDFs. `detect` identifies the file type. `validate` checks files by opening, saving, and reopening them. |

Run `lynxoffice help` for syntax supported by your installed version. See the [online command reference](https://lynxoffice.com/cli/#commands) for more examples and details.

## File changes and output paths

The `save` command writes into an existing `.xlsx` in place. Commands such as `slides --save` and `pdf protect` can also change the file you name. Operations that update Word comments or revisions can write back to the input file. When supported by the operation, use `-o` with a different file name to write a separate output. The example below uses `-o clean.docx` to save accepted revisions separately.

## Examples

Replace the example file names with paths to your own files. The formula example uses inline data.

~~~bash
# Evaluate a formula (prints 60)
lynxoffice formula '=SUM(A1:A3)' --data '[["10"],["20"],["30"]]'

# Print a spreadsheet range as TSV
lynxoffice query "report.xlsx" --range A1:B5

# Save a copy with tracked changes accepted
lynxoffice revisions "contract.docx" --accept-all -o "clean.docx"

# Show PDF page count and text availability
lynxoffice pdf info "document.pdf"
~~~

## Scripting

The output format depends on the command. For example, `query` prints TSV and `word --extract` prints JSON. The CLI writes errors such as a missing PDF to standard error. The `formula` command can print a spreadsheet error value such as `#DIV/0!` and still exit successfully. The `lynxoffice help` output lists the exit codes specific to `compare`. See the [scripting guide](https://lynxoffice.com/cli/#scripts) for usage patterns.

---

© 2009–2026 Kdan Mobile Software Ltd. All Rights Reserved.
