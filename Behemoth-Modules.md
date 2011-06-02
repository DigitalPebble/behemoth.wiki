# Core  

    usage: com.digitalpebble.behemoth.util.CorpusGenerator <localdir> <outputDFSdir> [--recurse]
    <localdir>            The input path on the local filesystem
    <outputDFSDIR>        The output path on HDFS
    --recurse             Process the input path recursively

    usage: com.digitalpebble.behemoth.util.CorpusReader  <inputDFSPath> [-showBinaryContent]
    <inputDFSPath>        The input path on HDFS
    --showBinaryContent   Print the first 200 characters of binary content. 

# GATE

    usage: com.digitalpebble.behemoth.gate.GATECorpusGenerator -i <input> -o <output> [--h]
    -i, --input           Behemoth corpus
    -o, --output          GATE corpus directory
    -h, --help            Print the help message
    
    usage: com.digitalpebble.behemoth.gate.GATEDriver <in> <out> <path_gate_file>
    <in>                  The input path on HDFS
    <out>                 The output path on HDFS
    <path_gate_file>      The path to the zip file on HDFS containing the GATE application.

# IO


# Mahout

# SOLR

# UIMA