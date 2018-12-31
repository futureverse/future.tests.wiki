# Project Status

1a. "Initial test suite"
- [x] Identify test scripts in future that are relevant for conformance testing
- [x] Group tests into frontend and backend tests (not necessary)
- [x] turn them into test functions of a new future.api.tests package
- [x] Develop top-level test functions that run all ~~frontend and~~ backend tests
- [x] Validate by running all future backends of the future package through these

1b. "Initial specification"
- [ ] Based on the existing future vignettes and the above initial test suite, distill a formal minimal specification of the frontend and the backend Future API. The specifications (set of requirements) should all be testable

1c. "Reiterate"
- [ ] With above specification and tests, a reiterative process will identify missing and redundant components
- [ ] New tests will be created and redundant will be removed
- [x] Tests will be optimized to shorten the total test time per backend
- [ ] At this stage, the test suite will be validated against all known future backend packages

1d. "Outreach"
- [x] Throughout the project, feature requests and issues will be gathered via e.g. GitHub and StackOverflow
- [x] HB will work with developers who have already shown interest in supporting futures in their frontends (e.g. BiocParallel, civis-r, drake, promises, and rmonad) or future backends (e.g. clustermq)

2. "Conformance testing of existing backends"
- [ ] Update package tests of future, future.BatchJobs, and future.batchtools to utilize (`Suggests:`) future.api.tests ~~with and without code coverage (covr) enabled~~ (the current implementation will not easily support covr)
- [x] Run reverse package dependency checks on future (done frequently)
- [ ] Finalize future.api.tests documentation
- [ ] All validation tests will run on continuous integration (CI) services Travis CI (Linux & macOS) and AppVeyor CI (Windows), as well as on R-Hub and the win-builder service
- [ ] HPC backends will be validated on two different UCSF compute clusters one using a Torque/PBS scheduler and one using an SGE scheduler
