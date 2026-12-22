<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# yaml

**Read YAML configuration files**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Parses the part of YAML 1.2 that configuration files use into a document that can be searched by path. The features that make YAML risky with untrusted input are deliberately left out.

## Features

- Block and inline mappings and sequences
- Plain, quoted, literal and folded text
- Null, boolean, integer and floating-point values
- Each error gives its kind and line number

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add yaml
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `yaml.parser` | `يامل.محلل` | Parsing, values and lookup |

## Notes

- Anchors, aliases, tags, complex keys and several documents in one file are reported as unsupported.
- This package reads YAML; it does not write it.

## License

[MIT](../../LICENSE)
