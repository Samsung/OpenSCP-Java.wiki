# Features
- [ ] Add lower security levels support
- [ ] Add card challenge verification if it was generated using pseudo-random
- [ ] Add BEGIN & END R-MAC SESSION SUPPORT

# Improvements

## Open Source
- [x] Configure CODEOWNERS ([commit](https://github.com/Samsung/OpenSCP-Java/commit/f09089fe22768758d76a46f8ee1fffc77f5a5c03))
- [x] Port documentation ([#1](/Samsung/OpenSCP-Java/issues/1), [#2](/Samsung/OpenSCP-Java/issues/2))
- [x] Fix minor inconsistencies ([#5](/Samsung/OpenSCP-Java/issues/5), [#6](/Samsung/OpenSCP-Java/issues/6), [#7](/Samsung/OpenSCP-Java/issues/7), [#8](/Samsung/OpenSCP-Java/issues/8), [#9](/Samsung/OpenSCP-Java/issues/9))
- [x] Configure CI ([#10](/Samsung/OpenSCP-Java/issues/10))
- [x] Make first release
- [ ] Create project avatar
- [ ] Configure relevant GitHub badges


## Implementation
- [ ] Add input parameters validation
- [ ] Add received RAPDUs validation
- [ ] Refactor & cleanup code, especially classes near the `initScp()` API
- [ ] Use external APDU lib OR Add `Apdu(byte[] / String)` constructor
- [ ] Make ScpKid class as a public for client's re-usage of constants
- [ ] SCP11: investigate & integrate "i" option usage

## Tests
- [ ] Implement a simple test app (preferably in a separate repository)
- [ ] Implement negative unit tests

## Infrastructure
- [ ] Add code style check
- [ ] Enable CodeQL check, fix issues

## Documentation
- [ ] Link repositories one to another, link with SR Blog articles
- [ ] Fix warnings from JavaDoc generation
- [ ] Ensure that README is understandable and easy to use for outside reader
- [ ] Integrate diagrams into README or Wiki
- [ ] Describe project files structure
- [ ] Add README for developers
- [ ] Add typical GitHub files - contributing guide, issue & PR  template, etc.
- [ ] Extract features list from specification, mark implemented and not implemented
- [ ] X509 certificates & GP certificates & SCP11 test vectors: tips, scripts, manual