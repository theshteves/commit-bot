# Graph-Beauty

An experimental, lightweight source-code formatter for COBOL, focused on improving the readability and consistency of legacy codebases.

## Overview

Graph-Beauty aims to provide a simple, dependency-light solution for formatting COBOL source files without modifying their underlying program logic.

The project focuses on traditional fixed-format COBOL while exploring compatibility with modern free-format implementations.

## Planned features

- Automatic indentation and alignment.
- Fixed-format and free-format support.
- Preservation of comments and string literals.
- Standardization of reserved keywords.
- Configurable formatting rules.
- Batch processing of `.cob`, `.cbl` and `.cpy` files.
- Command-line interface.
- Linux and Docker support.

## Formatting example

**Input:**

```cobol
       identification division.
       program-id. example.
       procedure division.
       display "Hello, World!".
       stop run.
```

**Expected output:**

```cobol
       IDENTIFICATION DIVISION.
       PROGRAM-ID. EXAMPLE.

       PROCEDURE DIVISION.
           DISPLAY "Hello, World!".
           STOP RUN.
```

## Development roadmap

- [ ] Source-code tokenizer.
- [ ] Fixed-format parser.
- [ ] Indentation engine.
- [ ] Keyword normalization.
- [ ] Copybook support.
- [ ] Configurable formatting profiles.
- [ ] Command-line interface.
- [ ] Automated regression tests.

## Project status

Early experimental development. The COBOL formatting engine is not yet implemented. The repository currently contains automated repository-maintenance infrastructure inherited from its upstream project.

## Contributing

Suggestions concerning COBOL dialects, formatting conventions and legacy source-code compatibility are welcome.

## License

See the [LICENSE](LICENSE) file for licensing information.
