IO commands are found in `behemoth-io.job`.

    usage: com.digitalpebble.behemoth.io.nutch.NutchSegmentConverterJob [-dir <segDir> | <segment>] <output>
    <segDir>              Nutch segment directory
    <segment>             individual segment
    <output>              The output path on HDFS.

Converts a [Nutch](http://nutch.apache.org) segment into a Behemoth corpus.

    usage: com.digitalpebble.behemoth.io.warc.WARCConverterJob <archive> <output>
    <archive>             The WARC archive on HDFS.
    <output>              The output path on HDFS.

Converts a [WARC archive](http://www.digitalpreservation.gov/formats/fdd/fdd000236.shtml) into a Behemoth corpus. 

[[Behemoth Modules]] | [[Home]]