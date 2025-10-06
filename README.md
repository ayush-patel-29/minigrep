# Minigrep

A simple command-line search tool written in Rust that searches for text patterns in files.

## Features

- Case-sensitive and case-insensitive search
- File content search
- Command line interface

## Usage

Basic command structure:
```sh
cargo run -- <search_term> <file_path>
```

Examples:
```sh
# Case sensitive search
cargo run -- Rust sample.txt

# Case insensitive search (using environment variable)
IGNORE_CASE=1 cargo run -- rust sample.txt
```

## Search Modes

1. **Case Sensitive**: Default search mode
2. **Case Insensitive**: Set by using the `IGNORE_CASE` environment variable

## Error Handling

The program will exit with proper error messages if:
- Not enough arguments are provided
- File cannot be read
- Other runtime errors occur

## Examples

```sh
# Search for "quick" in sample.txt
cargo run -- quick sample.txt

# Search for "RUST" ignoring case
IGNORE_CASE=1 cargo run -- rust sample.txt
```