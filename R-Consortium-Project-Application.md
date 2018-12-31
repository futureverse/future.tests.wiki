# Future Minimal API: Specification with Backend Conformance Test Suite

Applicant: [Henrik Bengtsson](https://github.com/HenrikBengtsson), [Department of Epidemiology and Biostatistics] and [UCSF Helen Diller Family Comprehensive Cancer Center], University of California San Francisco, USA; [henrik.bengtsson@gmail.com], [@henrikbengtsson]

_Comment_: I am the maintainer of the [future] package (Future API + parallel backend), future-backend packages [future.BatchJobs] and [future.batchtools], and async-framework-plugin packages [doFuture] and [BiocParallel.FutureParam].


## Summary

Building upon the existing [future] package, which provides a unified framework for asynchronous programming, I propose to develop a Future Minimal API Specification with a Conformance Test Suite that backends implementing futures can validate against.
This will lower the burden on backend maintainers to interpret what features need to be supported, which in turn will increase the likelihood that new future backends are implemented, e.g. on top of existing [clustermq], [processx], [rslurm], and [sys] packages.  Moreover, knowing that all future backends are conformant removes the burden on downstream developers that rely on the future frontend API for parallel processing on having to validate their code against all possible backends.
Finally, the proposed formal specification together with the test framework will provide a solid foundation for being able to extend the Future API with additional features, e.g. hook functions, optional bi-directional communications, progress updates, and resource specifications.
The end goal is to make powerful parallel and distributed processing easily available to more end users.

## Background

The Future API framework of the future package provides a simple, yet, powerful framework for writing asynchronous/parallel/distributed code in R in a unified manner.  It builds upon a programming construct known as futures (Friedman & Wise 1976 & 1977, Hibbard 1976, Baker & Hewitt 1977).  Futures are particularly well suited for functional languages such as R, where the evaluation of an expression depends only on a set of "input" arguments and has no side effects, and where the "output" is the value of the resolved expression.  The [future] package implements a Future API for R that allows us to decouple a regular assignment:
```r
v <- <expression>
```
into a pair of future-value assignments:
```r
f <- future(<expression>)
v <- value(f)
```
This decoupling provides a generic building block for asynchronous processing of R expressions.  It allows the otherwise blocking usage of an R expression’s value to be deferred to a later point in the program while allowing for other futures/expressions to be evaluated concurrently.  The third component of the Future API, `resolved(f)`, can be used to test, in a non-blocking way, whether the value of a future is available or not.  This makes it possible to orchestrate multiple futures at the same time in an efficient way.

How, when, and where future expressions are resolved do not matter for the correctness of the R program because, by design, their values are the same as when standard sequential R evaluation is used. Any available compute resource, specified via `future::plan()`, may, therefore, be used to resolve the futures, e.g. forked R processes or a remote cluster. The different backends available in the parallel package (part of the core R distribution) are supported via future itself, whereas high-performance compute (HPC) backends are supported via [future.batchtools] leveraging [batchtools]. Contrary to existing async frameworks, free variables (aka “globals”) are handled consistently with futures - both fully automatic and manual management is supported.

To emphasize the importance of a well-defined and well-tested Future API, an R program may also indirectly utilize future backends (of any kind) via other asynchronous frontends, e.g. [foreach], [BiocParallel], and [promises]. To date, the [doFuture] package provides access to all future backends for foreach meaning all R programs using foreach can now parallelize out-of-the-box also on very-large HPC environments (via the [future.batchtools] backend).


## The Problem

This far the number of future backends has been limited to only a few packages, making it possible to manually monitor them and curate a reasonable set of package tests (e.g. by adapting test scripts available in the future package) to assert that they meet the intended usage of the Future API.  Not only does this approach not scale well, but more importantly, it is prone to mistakes and some future features may never get tested.

### What problem do you want to solve?
Currently, there is a risk  Future Backend API packages are non-conformant, because:

* each developer of a future backend has to fully understand what it means to be conformant (without a formal specification)
* each backend developer is responsible for developing their own tests for conformance
* each backend developer needs to stay up-to-date with any Future API updates

### Why is it a problem?
Having to also write conformance tests when writing a new future backend:

* makes package development more complicated and resource demanding
* makes it less likely that new future-supporting backends are implemented

Using a non-conformant backend may result in:

* failed execution of an R script/analysis
* errors that are hard to detect, locate, and troubleshoot
* invalid results that pass unnoticed

### Who does it affect?
The lack of proper compliance tests for future backend packages introduces “uncertainty” related to the reliability of using futures and code that relies on them - an uncertainty that propagates in code, and in mind.  It affects all:

* end users who directly or indirectly utilizes R code that relies on futures
* backend package developers who wish to develop or maintains a parallel backend
* frontend package developers who directly or indirectly utilize futures

### What will solving the problem enable?
A proper Future API Specification and a common Future API Compliance Test Suite will:

* clarify for developers and users what futures are and how they may be used
* make it easier, and therefore more likely, to implement new future backends
* lower the risk for hard-to-troubleshoot errors
* make parallel computations more reliable and trustworthy

In addition, with these in place, it will be less complicated to extend the Future API with additional features, e.g. hook functions, optional bi-directional communications, progress updates, and resource specifications.  Making such features available to the Future Frontend API in a way that works across all future backends is complicated and risks breaking backward-compatibility with existing downstream code.  One of the objectives of this proposal is that by tightening up the Future API it will be more feasible to address these challenges.

## The Plan

### Stage 1. Conformance Test Suite and Specification
The [future] package describes a Future API through its code and vignettes, which has been implemented by backends future.BatchJobs and future.batchtools in addition to its self-contained backends that built on top of the parallel package.  The initial goal is to distill and refine these into an initial specifications and conformance tests.

* 1a. "Initial test suite" (Months 1-2; 5-7 workdays)
  Identify test scripts in future that are relevant for conformance testing, group tests into frontend and backend tests, and turn them into test functions of a new [future.api.tests] package.  Develop top-level test functions that run all frontend and backend tests.  Validate by running all future backends of the future package through these.

* 1b. "Initial specification" (Months 1-2; 5-7 workdays)  
  Based on the existing future vignettes and the above initial test suite, distill a formal minimal specification of the frontend and the backend Future API.  The specifications (set of requirements) should all be testable.

* 1c. "Reiterate" (Months 3-5; 15-20 workdays)  
  Next, with above specification and tests, a reiterative process will identify missing and redundant components.  New tests will be created and redundant will be removed.  Tests will be optimized to shorten the total test time per backend.  At this stage, the test suite will be validated against all known future backend packages.

* 1d. "Outreach" (Months 1-6; 5-15 workdays)  
  Throughout the project, feature requests and issues will be gathered via e.g. GitHub and StackOverflow.  HB will work with developers who have already shown interest in supporting futures in their frontends ([BiocParallel], [civis-r], [drake], [promises], and [rmonad]) or future backends ([clustermq]).  This may identify ambiguous and missing items of the specifications and the test suite, as well as features that do not fit in the Future Minimal API but in an extended version of it (to be done after this project).

Milestone: R package [future.api.tests] with a ‘Future Minimal API Specification’ (on GitHub)


### Stage 2.Conformance testing of existing backends

Update package tests of future, future.BatchJobs, and future.batchtools to utilize (`Suggests:`) future.api.tests with and without code coverage ([covr]) enabled.  Run reverse package dependency checks on future.  Finalize future.api.tests documentation.  All validation tests will run on continuous integration (CI) services [Travis CI] (Linux & macOS) and [AppVeyor CI] (Windows), as well as on [R-Hub] and the [win-builder] service.  HPC backends will be validated on two different UCSF compute clusters [one](https://ucsf-ti.github.io/tipcc-web/) using a Torque/PBS scheduler and [one](https://ucsf-hpc.github.io/wynton/) using an SGE scheduler. (Months 5-6; 5-7 workdays)


Milestone: [future.api.tests] (on CRAN) and updates to [future], [future.BatchJobs] and [future.batchtools] (on CRAN)


### Failure modes and recovery plan
Based on the work of the existing set of future packages, I anticipate neither technical nor logistical problems that could cause the proposed project to fail.


### The Team
While I am open to collaboration and welcome participants, I (Henrik Bengtsson) plan to do the majority of the work of this project myself.  If the proposal is accepted, and if time and UCSF logistics allow, I will attempt to hire a student.


## Dissemination
Development will be done via GitHub and released on CRAN under LGPL (>= 2). Communication, support, and feedback will be done via GitHub, R-devel, StackOverflow, and Twitter. I expect to blog twice on the [R Consortium Blog] and/or my personal [JottR] blog.


## How Can The ISC Help

I'm seeking the following support from the Infrastructure Steering Committee (ISC) based on an estimate of 46 (35 to 56) workdays (see The Plan):

* Funding: 10,000 USD (includes UCSF overhead and donated time)
* Publicizing: ISC announcements about the project, e.g. via blogs and tweets


[R Consortium Blog]: https://www.r-consortium.org/news/blog
[JottR]: https://jottr.org/
[Department of Epidemiology and Biostatistics]: http://epibiostat.ucsf.edu/
[UCSF Helen Diller Family Comprehensive Cancer Center]: http://cancer.ucsf.edu/
[henrik.bengtsson@gmail.com]: mailto:henrik.bengtsson@gmail.com
[@henrikbengtsson]: https://twitter.com/henrikbengtsson
[foreach]: https://cran.r-project.org/package=foreach 
[future]: https://cran.r-project.org/package=future 
[future.batchtools]: https://cran.r-project.org/package=future.batchtools
[future.BatchJobs]: https://cran.r-project.org/package=future.BatchJobs
[future.api.tests]: https://github.com/HenrikBengtsson/future.api.tests
[doFuture]: https://cran.r-project.org/package=doFuture 
[BiocParallel]: https://www.bioconductor.org/packages/BiocParallel/ 
[BiocParallel.FutureParam]: https://github.com/HenrikBengtsson/BiocParallel.FutureParam 
[promises]: https://github.com/rstudio/promises 
[drake]: https://cran.r-project.org/package=drake 
[rmonad]: https://github.com/arendsee/rmonad
[civis-r]: https://github.com/civisanalytics/civis-r 
[BatchJobs]: https://cran.r-project.org/package=BatchJobs 
[batchtools]: https://cran.r-project.org/package=batchtools 
[clustermq]: https://cran.r-project.org/package=clustermq 
[processx]: https://cran.r-project.org/package=processx
[rslurm]: https://github.com/SESYNC-ci/rslurm 
[sys]: https://cran.r-project.org/package=sys

[covr]: https://cran.r-project.org/package=covr

[nws]: https://cran.r-project.org/package=nws 
[opencpu]: https://cran.r-project.org/package=opencpu 

[Travis CI]: https://travis-ci.org
[AppVeyor CI]: https://www.appveyor.com/
[R-Hub]: http://r-hub.io/
[win-builder]: https://win-builder.r-project.org