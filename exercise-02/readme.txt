# Exercise 02 – Function Definitions

## Description
This exercise creates a directory for storing Bash function definitions. Two functions are created and imported into the shell environment through `.bashrc`.

## Features
- `cls` – clears the terminal.
- `listfiles` – lists files with detailed information.
- Supports specifying a directory when using `listfiles`.
- Functions are automatically loaded when `.bashrc` is read.

## Files
- `functions.sh` – contains the function definitions.
- `.bashrc` – loads the functions using the `source` command.

## Usage

Clear the terminal:

`cls`

List files in the current directory:

`listfiles`

List files in a specific directory:

`listfiles /etc`

## Loading Functions
The following line is added to `.bashrc`:

`source ~/bash-course/chapter-11/exercise-02/functions.sh`

This makes the functions available when a new shell session starts.
