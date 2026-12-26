# LearnGoWithTests

This repository documents my journey working through **[Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests/)**, a free GitBook by Chris James.

## What is *Learn Go with Tests*?

*Learn Go with Tests* teaches the Go programming language using **Test-Driven Development (TDD)**:
- **Red–Green–Refactor:** Write a failing test first, write the minimal code to make it pass, then refactor cleanly.
- **Idiomatic Go:** Learn Go's core concepts, standard library, and best practices by building small, well-tested examples.
- **Testing as a learning tool:** Use Go's built-in `testing` package (`go test`) to explore language features and design decoupled, maintainable code.

## What to Expect in This Repo

Over the next few weeks, I'll be working through the GitBook chapter by chapter, adding code and tests as I go:

1. **Go Fundamentals** — Hello World, integers, iteration, arrays & slices, structs, methods & interfaces, pointers & errors, maps.
2. **Testing & Design Patterns** — Dependency injection, mocking, concurrency, `select`, reflection, `sync`, `context`, property-based tests, and working with files/templates.
3. **Building an Application** — Putting everything together to build an HTTP server with routing, JSON handling, persistence, command-line apps, and WebSockets.

## Progress

### Go Fundamentals
- [x] [Hello, World](helloWorld/)
- [x] [Integers](integers/)
- [x] [Iteration](iteration/)
- [x] [Arrays & Slices](arraysAndSlices/)
- [x] [Structs, Methods & Interfaces](structMethodsInterfaces/)
- [x] [Pointers & Errors](pointersAndErrors/)
- [x] [Maps](maps/)

### Testing & Design Patterns
- [x] [Dependency Injection](dependencyInjection/)
- [x] [Mocking](mocking/)
- [x] [Concurrency](concurrency/)
- [ ] [Select](select/)

## Running Tests

To run all tests in the repository:

```bash
go test ./...
```
