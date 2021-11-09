There are the following extra failures compared to amd64 clang

### Tests in none

```
none/tests/fdleak_cmsg                   (stderr)
none/tests/manythreads
```
manythreads - aborts after running 8192 threads, see issue #85  


### Tests in memcheck

```
memcheck/tests/dw4
memcheck/tests/leak-cases-full           (stderr)
memcheck/tests/leak-cases-summary        (stderr)
memcheck/tests/leak-cycle                (stderr)
memcheck/tests/leak-tree                 (stderr)
memcheck/tests/leak_cpp_interior         (stderr)
memcheck/tests/lks                       (stderr)
memcheck/tests/manuel1                   (stderr)
```

dw4 - one different error message and one difference to location of error. See issue #125  

### Tests in DRD

```
== 126 tests, 12 stderr failures, 1 stdout failure, 0 stderrB failures, 0 stdoutB failures, 0 post failures ==
drd/tests/annotate_smart_pointer         (stderr)
drd/tests/annotate_trace_memory          (stderr)
drd/tests/annotate_trace_memory_xml      (stderr)
```

annotate* - extra errors, see issue #126  

### Tests in none

```
Bug 445032
valgrind/memcheck crash with SIGSEGV when SIGVTALRM timer used and libthr.so associated
```
