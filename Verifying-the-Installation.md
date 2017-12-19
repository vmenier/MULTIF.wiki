A set of regression tests can be run to verify your installation. Simply enter your MULTI-F root directory and run:

```
python regression.py -n 1 -c 8
```

where the ``-n`` is used to specify that 1 analysis will be run at a time (necessary for finite difference gradient calculations) and ``-c`` is used to specify that each analysis will use 8 cpus when testing parallel calculations. The results of the tests will be output to a ``regression.out`` file located in the MULTI-F root directory. Each test result in the file will have a name and brief description of the test, followed by the directory the test was run in (by default this is ``MULTIF/local/test_name``), the status of the test (passed, diffed, or failed), and the duration of the test.

A passed test means that your test results are within 1e-6 of their expected values. A diffed test means that the test results were within 1% of their expected values, which is not necessarily cause for concern. A failed test means that the test results were outside 1% of their expected values. All information pertaining to a failed test can be obtained by looking in the directory in which the test was run in which is given in the regression output file. Standard out and standard error filestreams are saved to ``stdout.txt`` and ``stderr.txt``, respectively.

**Note that running the 2 high-fidelity regression tests will take a long time (~3 hours on 8 cores each). The user can edit regression.py to avoid running these two tests.**