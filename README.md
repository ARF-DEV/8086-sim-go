# 8086 Decoder

> **Note:** This README is AI-generated. The code itself was not written by AI.
>
> The code originally lives in my [perf-aware-programming](https://github.com/ARF-DEV/perf-aware-programming/tree/main/part1/0005-8086-decoder)
> repo, as part of the *Performance-Aware Programming* course exercises. It was
> copied into its own repo here so the 8086 decoder is easier to find and view.

A small Go program that decodes 8086 machine code. It can disassemble a raw
binary into assembly, or execute it in a simple simulator and report the
resulting CPU state.

## Usage

```sh
# Disassemble a file
go run main.go <file>

# Execute the instructions and print final registers/flags
go run main.go -exec <file>

# Execute and dump the final 1 MB memory image to simulator_data.data
go run main.go -dump <file>
```

Input files are raw machine code. The sample inputs under
`internal/v2/files/` come from the *Performance-Aware Programming* course
listing exercises, with matching `*_expected` files containing the expected
disassembly.

## Layout

- `main.go` — CLI entry point and flag parsing.
- `internal/v2/` — the current decoder: instruction decoding, disassembly,
  and the simulator (registers, flags, memory, clocks).
- `internal/v1/` — earlier implementation, kept for reference.

## Tests

```sh
go test ./...
```

The tests disassemble the sample listings and compare the result against the
`*_expected` files.

## Requirements

- Go 1.23.3 or newer.
