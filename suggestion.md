# Suggestion for Selenium Issue #17843

## Issue Title

`[java] LoggingOptionsTest#captureStderrDuring doesn't clean up leaked root-logger handlers`

## Issue Reference

https://github.com/SeleniumHQ/selenium/issues/17843

## Problem

The `captureStderrDuring` test helper temporarily replaces `System.err`
to capture output. During this process, Selenium logging can add
handlers to the root logger.

When the helper finishes, it restores `System.err`, but newly added
logging handlers may remain attached to the root logger. Those handlers
can continue writing to the old capture buffer and may affect later
tests running in the same JVM.

The Selenium issue notes that the similar `captureStdOutAndErrDuring`
helper already has a cleanup mechanism, while `captureStderrDuring` does
not.

## Suggestion

The cleanup logic used by `captureStdOutAndErrDuring` should also be
applied to `captureStderrDuring`.

The helper should:

1.  Save the current root logger handlers before changing `System.err`.
2.  Execute the test action while capturing `System.err`.
3.  Restore the original `System.err` in a `finally` block.
4.  Compare the current root logger handlers with the saved handlers.
5.  Remove and close every handler that was added during the capture
    operation.
6.  Add a regression test that verifies no additional root logger
    handlers remain after `captureStderrDuring` completes.

## Expected Benefit

This change would:

-   Prevent logging handlers from leaking between tests.
-   Avoid writing to discarded output buffers.
-   Make test execution more isolated and reliable.
-   Reduce flaky or unexpected logging behavior in the Java test suite.
-   Keep the two related stream-capture helpers consistent.

## Proposed Validation

A regression test should call `captureStderrDuring` multiple times and
verify that the number of root logger handlers returns to its original
value after each call.

It should also verify that the original `System.err` stream is restored
even when the wrapped test action throws an exception.

## Priority

**Medium**

The issue is mainly related to test reliability and resource cleanup
rather than normal Selenium user functionality, but fixing it can
improve the stability and isolation of Selenium's Java test suite.

## Conclusion

The recommended solution is to reuse the existing handler snapshot and
cleanup pattern from `captureStdOutAndErrDuring` in
`captureStderrDuring`, together with a regression test for handler
leakage. This is a small, focused change that improves test isolation
without changing Selenium's public API.
