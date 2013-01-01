# Core  

Core commands are found in `behemoth-core.job`.

    usage: com.digitalpebble.behemoth.util.CorpusGenerator -i <localdir> -o <outputDFSdir> [--recurse] [--unpack]
    <localdir>            The input path on the local filesystem
    <outputDFSDIR>        The output path on HDFS
    --recurse             Process the input path recursively
    --unpack              Unpack archives
    --metadata              Add document metadata separated by semicolon e.g. -md source=internet;label=public"

CorpusGenerator is used to ingest a corpus of documents on the local filesystem as a collection of Behemoth documents stored in a SequenceFile on HDFS. 

    usage: com.digitalpebble.behemoth.util.CorpusReader -i <inputDFSPath> [-c] [-t] [-a] [-m]
    <inputDFSPath>        The input path on HDFS
    -c   Print the first 200 characters of binary content
    -t   Display the text
    -m   Display the metadata
    -a   Display the annotations

CorpusRead is used to print out the contents of documents stored in a SequenceFile on HDFS.

[[Behemoth Modules]] | [[Home]]