# OfficeGo Pro — third-party sources and relinking materials

This repository distributes library sources, upstream license notices, build recipes and permitted application object files for OfficeGo Pro. The proprietary application source and signing credentials remain private.

## OfficeGo Pro 1.0.2 (65)

[Download the library sources and relinking materials](https://github.com/sshouiki/officego-open-source/releases/tag/officego-1.0.2-65).

Verify `OfficeGo-1.0.2-65-library-sources-and-relink.zip` with SHA-256 `12c13ecf0a5297a5ffb1b88623855cc8e2a4095e9893fb99fa16c4e801fe2b03`. The matching signed IPA has SHA-256 `25588632c19c1a9bc9eb1d8581c4e6d227d3cfbd9bab5e87d460480e331d92c2`.

The ZIP includes library sources, license notices, 203 application objects and three adapters. Start with `README.txt`, `INSTALLATION.txt` and `RECIPIENT-TERMS.txt`. The tests linked modified CMobi and CCHM libraries against both the build inputs and the exact recipient objects. A full installation signed by a recipient and a complete independent reproduction of the build remain untested.

## OfficeGo Pro 1.0 (63)

[Download the release materials](https://github.com/sshouiki/officego-open-source/releases/tag/officego-1.0-63).

Package: `OfficeGo-1.0-63-library-sources-and-relink.zip`

SHA-256: `63168a677152b659b62ecd403b7df601457addbcaca8f6baf8022b673081e3d5`

The archive contains the sources and patches for VLC/VLCKit and collected dependencies, libmobi and CHMLib source, 203 application objects and three adapter objects, instructions, notices and a per-file integrity manifest. See `RECIPIENT-TERMS.txt` inside for permission to relink and debug modified LGPL libraries. Third-party works retain their own licenses.

Verified: source-input hashes, native relinking with modified static libraries, an independent rebuilt VLC/VLCKit framework, retained-module checks, replacement-library WAV/AAC playback on iPad, and production distribution signing. A recipient-signed full application installation has **not** been tested. The evidence records these scopes separately; this is not a legal certification.

The matching production IPA has SHA-256 `ef88cbb55cca9368aa71ab9d2731c0bf39f8b30a15c9ea2822e507170e3e16f9`. Publication of these materials does not imply App Store approval.

For assistance obtaining corresponding materials: sshouiki@gmail.com.
