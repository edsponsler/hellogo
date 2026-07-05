# hellogo

A simple Go application that demonstrates Go module basics, custom local package imports, and the use of the `replace` directive in `go.mod`.

This project is created as part of the Boot.dev Go curriculum.

## Features

- **String Reversal:** Includes a custom `mystrings` package with a thread-safe string reversal function (`Reverse`).
- **Local Module Replacement:** Shows how to split code into separate sub-packages/sub-modules locally without publishing them to GitHub first.

## Project Structure

```text
├── go.mod          # Go module file containing local package replacement
├── main.go         # Entry point of the application
├── mystrings/      # Local package for string utilities
│   └── mystrings.go
└── README.md       # Project documentation
```

## How It Works

Go modules typically expect packages to be hosted online (e.g. on GitHub). To import a local package that hasn't been pushed to a remote repository yet, this project uses the `replace` directive in [go.mod](file:///home/ed/workspace/github.com/edsponsler/hellogo/go.mod):

```go
replace github.com/edsponsler/mystrings => ./mystrings
```

This tells the Go compiler to look inside the local `./mystrings` directory whenever `github.com/edsponsler/mystrings` is imported in the source code.

## Requirements

- **Go:** 1.21 or higher (developed using `go 1.26.4`)

## How to Run

To run the application, navigate to the project directory in your terminal and execute:

```bash
go run main.go
```

**Expected Output:**
```text
dlrow olleh
```
