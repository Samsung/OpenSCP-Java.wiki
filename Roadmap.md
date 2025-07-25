# Features
- [ ] Add lower security levels support
- [ ] Add card challenge verification if it was generated using pseudo-random
- [ ] Add BEGIN & END R-MAC SESSION SUPPORT

# Improvements

## Open Source
- [x] Configure CODEOWNERS ([commit](https://github.com/Samsung/OpenSCP-Java/commit/f09089fe22768758d76a46f8ee1fffc77f5a5c03))
- [x] Port documentation ([#1](/Samsung/OpenSCP-Java/issues/1), [#2](/Samsung/OpenSCP-Java/issues/2))
- [x] Fix minor inconsistencies ([#5](/Samsung/OpenSCP-Java/issues/5), [#6](/Samsung/OpenSCP-Java/issues/6), [#7](/Samsung/OpenSCP-Java/issues/7), [#8](/Samsung/OpenSCP-Java/issues/8), [#9](/Samsung/OpenSCP-Java/issues/9))
- [ ] Make first release
- [ ] Configure CI ([#10](/Samsung/OpenSCP-Java/issues/10))
- [ ] Create project avatar
- [ ] Configure options from the [Security](https://github.com/Samsung/OpenSCP-Java/security) page
- [ ] Secure repository using GitHub tools - [link](https://docs.github.com/en/repositories/creating-and-managing-repositories/best-practices-for-repositories#secure-your-repository)
- [ ] Investigate & configure relevant badges - [example project](https://github.com/Samsung/LPVS), [example tool](https://shields.io/) 
- [ ] Investigate [LPVS](https://github.com/Samsung/LPVS) repository for more practices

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
- [ ] Fix warnings from JavaDoc generation
- [ ] Ensure that README is understandable and easy to use for outside reader
- [ ] Integrate diagrams into README or Wiki
- [ ] Describe project files structure
- [ ] Add README for developers
- [ ] Add typical GitHub files - contributing guide, issue & PR  template, etc.
