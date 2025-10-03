# c14n-rs

Pure Rust implementation of XML Canonicalization (C14N) supporting C14N 1.0, 1.1, and Exclusive C14N for XML digital signatures and document comparison

## Overview

> ⚠️ **Work in Progress**: This library is in early development and not yet ready for production use. APIs are subject to change.

[![Status](https://img.shields.io/badge/status-work%20in%20progress-yellow)](https://github.com/billrisher/c14n-rs)
[![Build Status](https://img.shields.io/badge/build-not%20published-lightgrey)](https://github.com/billrisher/c14n-rs)



This library provides a complete implementation of XML Canonicalization, allowing you to convert XML documents into their canonical form. This is essential for XML digital signatures, document comparison, and ensuring consistent XML representation across different systems.

## Features

- **Pure Rust implementation** - No external C dependencies
- **Multiple C14N versions** - Support for:
  - [Canonical XML 1.0](https://www.w3.org/TR/xml-c14n) (C14N 1.0)
  - [Canonical XML 1.1](https://www.w3.org/TR/xml-c14n11) (C14N 1.1)
  - [Exclusive XML Canonicalization 1.0](https://www.w3.org/TR/xml-exc-c14n/) (exc-C14N)
- **With/without comments** - Configurable comment handling
- **Safe and efficient** - Memory-safe with zero-copy parsing where possible
- **Standards compliant** - Passes W3C test suites

## Roadmap

- [ ] Core C14N 1.0 implementation
- [ ] C14N 1.1 support
- [ ] Exclusive C14N support
- [ ] W3C test suite integration
- [ ] Comment handling options
- [ ] Comprehensive benchmarks

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## License

This project is licensed under either of:

- Apache License, Version 2.0, ([LICENSE-APACHE](LICENSE-APACHE) or http://www.apache.org/licenses/LICENSE-2.0)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or http://opensource.org/licenses/MIT)

at your option.

## References

- [Canonical XML Version 1.0](https://www.w3.org/TR/xml-c14n)
- [Canonical XML Version 1.1](https://www.w3.org/TR/xml-c14n11)
- [Exclusive XML Canonicalization Version 1.0](https://www.w3.org/TR/xml-exc-c14n/)
- [XML Signature Syntax and Processing](https://www.w3.org/TR/xmldsig-core/)

## Acknowledgments

This implementation is based on the W3C XML Canonicalization specifications and benefits from insights gained from existing implementations in other languages.

> "If I have seen further, it is by standing on the shoulders of giants,"
>
> — Sir Isaac Newton