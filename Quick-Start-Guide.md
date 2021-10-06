# Installation
1. Install the Nim programming language to your machine. Further information are provided on the [[official Nim installation site. | https://nim-lang.org/install.html]]
2. Install FETA via the [[Nimble package manager. | https://github.com/nim-lang/nimble#installation]] Nimble is installed automatically for any Nim version after 0.15.0. To install FETA use the following command:
```console
nimble install feta
```

After the installation process is finished, you might need to take extra steps, to use all available functionalities of the FETA language. Since FETA be used as an interface to send e-mails or to load spreadsheets from [[Google Sheets| https://www.google.com/sheets/about/]], some credentials have to be entered, to use these functionalities.
## E-Mail

## Google Sheets

# Basics
FETA is a domain-specific language, embedded in the Nim programming language. This means, that the FETA language is an interface for an office automation library. Both the interface and the library are written in Nim and are therefore subsets of the Nim programming language.
This is a list of all FETA-statements and what functionality they are interfacing:
```
 Value1 | Value2 | ValueN
```
Creates a new Row-object with n values. Values will be interpreted automatically and be saved as Cell-objects in the new Row.

```
row.INSERT:
    value1
    ...
    valueN
```
Appends all n values to the end of the row.

```
SHOW spreadsheet
```

Pretty-prints the given spreadsheet to console 


```
CREATE_SPREADSHEET:
    Row1
    ...
    RowN
```
Creates a new Spreadsheet from the given rows. The first given row will automatically be interpreted as the header of the new spreadsheet.

```
spreadsheet.ADDROW:
    Row1
    ...
    RowN
```

Appends all the given rows to the spreadsheet.

```
spreadsheet.REMOVEROW:
    Index1
    ...
    IndexN
```
Removes all rows, given by index, from the spreadsheet.

```
spreadsheet.LENGTH
```
Returns the number of rows of the spreadsheet.

```
spreadsheet.ADDCOLUMN:
    row1
    ...
    rowN
```
Interprets all given row-objects as columns, and adds these columns to the spreadsheet.

```
spreadsheet.REMOVECOLUMN:
    name1
    ...
    nameN
```
Removes all columns, which names are given, from the spreadsheet.

```
spreadsheet.RENAMECOLUMN:
    FROM:
         old_name
    TO:
        newName
```
Renames the column stated under FROM, to the value under TO.

```
FROM_PROC:
    generic_proc() : SpreadSheet
```
Creates a new SpreadSheet from the generic proc. The proc can be given in the form of a passed proc(), or of a code block, which at some point returns a SpreadSheet-object. This functionality is especially useful, when working in server environments, where dynamic outputs are needed.
# Examples