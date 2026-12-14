# Exercise 01 – Print Man Pages

## Description
This exercise creates a Bash function called `printman` in the `.bashrc` file. The function makes it possible to send manual pages to a printer using a simple command.

For testing purposes, a test printer is simulated by saving the manual page as a text file.

## Features
- Prints a manual page by entering a command name.
- Supports selecting a specific manual section.
- Saves the output in the `printer-test` directory.
- Displays a confirmation message after printing.

## Commands used
- `function` – creates a reusable Bash function.
- `man` – displays manual pages.
- `>` – redirects output to a file.
- `$1` and `$2` – handle function arguments.
- `.bashrc` – loads the function into the shell environment.

## Usage

Print a manual page:

`printman ls`

Print a specific section:

`printman 5 passwd`

## Test printer
The simulated printer saves the output to:

`printer-test/printout.txt`
