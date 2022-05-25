There are the following extra failures compared to amd64 clang

### Tests in none

```
none/tests/fdleak_cmsg                   (stderr)
none/tests/manythreads
```
manythreads - aborts after running 8192 threads, see issue #85  
fdleak_cmesg - I think that this is a FreeBSD regression, see issue #164  


### Tests in memcheck

```
memcheck/tests/dw4
memcheck/tests/leak_cpp_interior         (stderr)
memcheck/tests/manuel1                   (stderr)
```

dw4 - one different error message and one difference to location of error. See issue #125  
leak_cpp_interior - I think that this is a pointer to memory hanging around in ECX  

### Tests in DRD

```
== 126 tests, 12 stderr failures, 1 stdout failure, 0 stderrB failures, 0 stdoutB failures, 0 post failures ==
drd/tests/annotate_smart_pointer         (stderr)
drd/tests/annotate_trace_memory          (stderr)
drd/tests/annotate_trace_memory_xml      (stderr)
```

annotate* - extra errors  
