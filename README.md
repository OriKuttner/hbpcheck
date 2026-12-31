# hbpcheck

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

**hbpcheck** is a lightweight, standalone validator and integrity checker for **Helicon Book Package (HBP)** audiobooks and digital books, written in pure [OmniFlux](https://github.com/OriKuttner/omniflux).

It inspects and validates the physical container structure, metadata compliance, XML integrity, manifest references, and navigation hierarchy according to the **[HBP Specification](hbp.md)**.

---

## What is HBP?

**HBP (Helicon Book Package)** is an open, modern digital book format designed specifically for streamlined audiobooks and standalone publications. Built on standard ZIP packaging and EPUB-compatible XML metadata, HBP eliminates legacy overhead (such as complex SMIL Media Overlays) while natively championing high-efficiency speech compression (**Opus encoded within an MP4 container**).

For full technical details, see the official specification document:
👉 **[Helicon Book Package (HBP) 1.0 Specification](hbp.md)**

---

## Validation Checks

`hbpcheck` performs comprehensive validation across multiple layers:

1. **Physical Container & ZIP Layout:**
   - Verifies the ZIP archive integrity.
   - Ensures `mimetype` exists as the very first file in the archive and is stored uncompressed (`STORED`, 0% compression).
   - Confirms exact `mimetype` contents: `application/hbp+zip`.

2. **Container Directory (`META-INF`):**
   - Checks for valid `META-INF/container.xml`.
   - Locates and parses the rootfile path to the package document (`.opf`).

3. **Package Document (`content.opf`):**
   - Full XML syntax and well-formedness validation with line-level error diagnosis.
   - Verifies required Dublin Core metadata (`dc:identifier`, `dc:title`, `dc:language`).
   - Validates `<manifest>` items and corresponding `<spine>` reading order.
   - Ensures all manifest items reference existing files within the package archive.
   - Validates audio `media-type` declarations (e.g., `audio/mp4`).

4. **Navigation & Table of Contents:**
   - Validates the navigation document (`toc.xhtml` / NCX).
   - Verifies all navigation anchor targets and spine alignments.

---

## Prerequisites

- **[OmniFlux](https://github.com/OriKuttner/omniflux)** – The fast, procedural systems programming language powering `hbpcheck`.

Clone and build OmniFlux:
```bash
git clone https://github.com/OriKuttner/omniflux.git
cd omniflux
make
sudo make install
```

---

## Installation & Running

You can run `hbpcheck` directly with OmniFlux or build a standalone native binary using `--compile-only`:

### Run directly with OmniFlux:
```bash
omniflux hbpcheck.of -- my_audiobook.hbp
```

### Compile to a standalone binary:
```bash
omniflux hbpcheck.of --compile-only
```
This produces the standalone executable `./hbpcheck`.

---

## Usage

```bash
hbpcheck [-v] <path-to-file.hbp>
```

### Options:
- `-v`, `--verbose`: Enable verbose output showing all passed inspection checks.

### Examples:

Standard validation:
```bash
./hbpcheck sample_book.hbp
```

Verbose validation:
```bash
./hbpcheck -v sample_book.hbp
```

Exit codes:
- `0`: Book is valid (no errors).
- Non-zero: Validation failed or file errors were detected.

---

## Related Projects

- **[OmniFlux Language](https://github.com/OriKuttner/omniflux)** – The procedural programming language used to build `hbpcheck`.
- **[lpf2hbp](https://github.com/OriKuttner/lpf2hbp)** – Command-line converter from W3C Audiobooks (`.lpf`) to HBP with Opus/MP4 audio encoding.
- **hbpmaker** – Full GUI workstation and editor for creating, mastering, and packaging HBP and EPUB publications.

---

## License

This project is free software licensed under the **GNU General Public License v3.0 or later (GPL-3.0-or-later)**.  
See the [LICENSE](LICENSE) file for the complete license text.
