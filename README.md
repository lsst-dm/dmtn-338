[![Website](https://img.shields.io/badge/dmtn--338-lsst.io-brightgreen.svg)](https://dmtn-338.lsst.io)
[![CI](https://github.com/lsst-dm/dmtn-338/actions/workflows/ci.yaml/badge.svg)](https://github.com/lsst-dm/dmtn-338/actions/workflows/ci.yaml)

# USDF Storage Architecture at S3DF

## DMTN-338

The US Data Facility (USDF) for the Vera C. Rubin Observatory is hosted at SLAC's Shared Science Data Facility (S3DF). The USDF's storage architecture is a heterogeneous, multi-tier system designed to handle the full lifecycle of Rubin data — from real-time image acquisition at the Summit in Chile, through embargo-period processing, to long-term publication and archival for science users worldwide.
This document describes the architecture of each storage tier, the data flows between them, dependent services and workflows, and operational considerations.

**Links:**

- Publication URL: https://dmtn-338.lsst.io
- Alternative editions: https://dmtn-338.lsst.io/v
- GitHub repository: https://github.com/lsst-dm/dmtn-338
- Build system: https://github.com/lsst-dm/dmtn-338/actions/


## Build this technical note

You can clone this repository and build the technote locally if your system has Python 3.11 or later:

```sh
git clone https://github.com/lsst-dm/dmtn-338
cd dmtn-338
make init
make html
```

Repeat the `make html` command to rebuild the technote after making changes.
If you need to delete any intermediate files for a clean build, run `make clean`.

The built technote is located at `_build/html/index.html`.

## Publishing changes to the web

This technote is published to https://dmtn-338.lsst.io whenever you push changes to the `main` branch on GitHub.
When you push changes to a another branch, a preview of the technote is published to https://dmtn-338.lsst.io/v.

## Editing this technical note

The main content of this technote is in `index.md` (a Markdown file parsed as [CommonMark/MyST](https://myst-parser.readthedocs.io/en/latest/index.html)).
Metadata and configuration is in the `technote.toml` file.
For guidance on creating content and information about specifying metadata and configuration, see the Documenteer documentation: https://documenteer.lsst.io/technotes.
