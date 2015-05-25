XEvePro has been designed so that no changes to the Scala code would be required for any combination of XML events, EPL query modules or output CSV as long as event time is expressed in xsd:dateTime and all elements are compatible with Esper.

# Esper configuration

Mainly described in Esper documentation. The main points in the sample `src/main/resources/esper_config.xml` are:

1. Turn off Esper internal timer so that time can be synced to incoming events.
2. Define event types and reference their XSD-schemas. In the sample two event types with schemas referenced from the same folder are defined.

# XEvePro parameters

One special value is extracted from the query modules. A sample from `input/queries_parameters.epl`:

    create constant variable long finalTimeAdvance = 32400L;

`finalTimeAdvance` defines the number of seconds to advance in Esper internal time at the end of execution. The purpose is to output any results, which may be waiting for a timeout when input events are finished. If no value is available, a note is printed and no final timing advance is done.

Other variables and constants can be used between EPL query modules as described in the Esper documentation.

# Time extraction

EPL queries to extract xsd:dateTime format timing information from events need to be provided. For these it is required that:

1. Each query has an @Name-tag starting with "XSDDateTime:"
2. The value is selected `as XSDDateTime`
A sample is provided in `input/time_extract.epl`.

_Note: XEvePro checks that time doesn't move backwards. New time events for Esper are only generated when time value in ms increases._

# Output configuration

Currently the only available output format is CSV (comma-separated values) without quotes. The ordering of the fields looks alphabetical based on column names, so the sample is defining names "...as A, ... as B, ..." to achieve the desired order of columns. The @Name-tag of the output-producing queries has to start with "CSV:". A sample is available as the last two queries in `input/queries_comm_pack.epl`.

_Note: The current implementation is relying on Esper's `getUnderlying` and `toString`. Parsing of the CSV depends on "=" characters and spaces and will produce faulty output, if either spaces or equal-characters appear in the result strings._

# Events

Incoming events are expected to be provided in a file, separated by newline. The current parser is very simple: It only looks for an opening tag and after finding one, will append lines to the event until the corresponding closing tag is found. No header line is supported. A sample is available in `input/eventRun_sample.xml`.

# Credits

The included [example from pharmaceutical industry](http://windermere.aston.ac.uk/~solankm2/papers/MonikaSolankiISWC2014.pdf) appears courtesy of [Monika Solanki](http://www.monikasolanki.com).