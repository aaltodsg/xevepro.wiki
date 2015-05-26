A list of command line arguments is printed, if XEvePro is executed without arguments.

Arguments: -h -v --csv-output=csvfile -r rulefile --time=timefile -i eventfile 

* -h: Display this help text and terminate processing.
* -v: Display build info. _Note: Comes from build.sbt and for some reason is not updated when compiling with IDEA._
* -r rulefile: Name of an EPL module file.
* -i eventfile: Name of a file with XML-format events.
* --csv-output=csvfile: Name of the file, where CSV output will be written. Defaults to '/dev/stdout'.
* --time=timefile: Starts a timer from the parameter onwards. '--time=-' outputs to '/dev/stdout'.

Note: SBT seems to get confused if there are space characters in an argument, which doesn't start with ". As a temporary fix, space is also permitted as a separator for csv-output and time.

Arguments are processed in the order of appearance and they may occur multiple times. Examples:

1. EPL modules should be loaded before events.
2. Timing is carried out from the `--time` parameter onwards.
3. Multiple query modules and event files can be specified.
4. Output based on different event files can be directed to different output files.

Example (in SBT):

    run -r input/time_extract.epl -r input/queries_parameters.epl -r input/queries_comm_pack.epl --time=- -i input/eventRun_sample.xml
