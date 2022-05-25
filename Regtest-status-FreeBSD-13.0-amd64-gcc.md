### Tests in memcheck

99.2% good

```
== 252 tests, 2 stderr failures, 0 stdout failures, 0 stderrB failures, 0 stdoutB failures, 0 post failures ==
memcheck/tests/descr_belowsp             (stderr)
memcheck/tests/gone_abrt_xml             (stderr)
```

descr_belowsp - missing info on stack guard in message. See issue #101  
gone_abrt_xml - differences in signal details. See issue #102  

## Tests in drd

DRD - 97.6% good

```
== 127 tests, 3 stderr failures, 0 stdout failures, 0 stderrB failures, 0 stdoutB failures, 0 post failures ==
drd/tests/fork-parallel                  (stderr)
drd/tests/thread_name_freebsd            (stderr)
drd/tests/trylock                        (stderr)
```
fork-parallel - intermittent failure, see issue #170  
thread_name_freebsd - testcase crashes with SIGSEGV, see issue #172  
trylock - pthread_rwlock_trywrlock changed to pthread_rwlock_wrlock in callstack, see issue 171  


### Tests in helgrind

Helgrind - 96.4% good

```
== 55 tests, 1 stderr failures, 0 stdout failures, 0 stderrB failures, 0 stdoutB failures, 0 post failures ==
helgrind/tests/tls_threads               (stderr)

```
tls_threads - a test for Linux-specific detection of tls which can't work on FreeBSD. See issue #113  

All other tests pass