# Core  

Core commands are found in `behemoth-core.job`.

    usage: com.digitalpebble.behemoth.util.CorpusGenerator <localdir> <outputDFSdir> [--recurse]
    <localdir>            The input path on the local filesystem
    <outputDFSDIR>        The output path on HDFS
    --recurse             Process the input path recursively

CorpusGenerator is used to ingest a corpus of documents on the local filesystem as a collection of Behemoth documents stored in a SequenceFile on HDFS. 

    usage: com.digitalpebble.behemoth.util.CorpusReader  <inputDFSPath> [-showBinaryContent]
    <inputDFSPath>        The input path on HDFS
    --showBinaryContent   Print the first 200 characters of binary content. 

CorpusRead is used to print out the contents of documents stored in a SequenceFile on HDFS.

[[Behemoth Modules]] | [[Home]]