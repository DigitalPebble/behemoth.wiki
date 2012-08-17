## Processing in Mahout

In order to be able to extract the document IDs after the clustering, there are several steps that have to be followed in Mahout after building a training corpus with Gate, processing with TIKA etc.

### SparseVectorsFromBehemoth

When generating the vectors, you have to add the _--namedVector_ flag as in the following:

> ./bin/hadoop jar ./behemoth-mahout*job.jar com.digitalpebble.behemoth.mahout.SparseVectorsFromBehemoth -i "path to input" -o "path to output" -a org.apache.lucene.analysis.WhitespaceAnalyzer --namedVector 

a detailed description of all options can be found [here](https://github.com/DigitalPebble/behemoth/wiki/Mahout-module)

### Kmeans Clustering

When doing kmeans, you have to take care to either compute the initial clusters using _canopy_ in mahout 
or set the _-k_ flag to a number for the clusters you aim to have. If _k_ is set, it will write the randomly
selected initial points even when the cluster folder is not empty.
The _--clustering_ flag has to be set for the document/cluster mapping, which then also creates a _ClusteredPoints_ directory.

> ./bin/mahout kmeans -i "path to input vectors folder" -o "path to output cluster folder" -c "path to initial clusters" -dm org.apache.mahout.common.distance.CosineDistanceMeasure -x 10 -ow -k 10 -cd 0.1 **--clustering**


Other options in kmeans include the following [flags](https://github.com/DigitalPebble/behemoth/wiki/Mahout-Commands-for-Different-Processing-Steps)


### ClusterDocumentIDdumper

> ./bin/hadoop jar ./behemoth-mahout*job.jar com.digitalpebble.behemoth.mahout.util.ClusterDocIDDumper -i  .../clusteredPoints -o cluster-mapping


### Clusterdump & Seqdumper

There are different ways to analyse the results:

**Clusterdump:**

Here the _--pointsDir_ flag has to be set, pointing to the _ClusteredPoints_ directory created in the previous step. 
The output .txt file lists the different clusters and also the files in that cluster. Using the -n flag you can specifiy the number of top terms that will be listed for each cluster. 

>./bin/mahout clusterdump -i "path to previous cluster folder + "/clusters-*-final" -d "path to dictionary file" +/dictionary.file-0" -dt sequencefile -b 100 -n 20 -dm org.apache.mahout.common.distance.CosineDistanceMeasure --pointsDir "path to cluster folder"+ /clusteredPoints -o cluster-output.txt 

(here the .txt files are saved locally when using hdfs)

Other options in the clusterdump include the following [flags](https://github.com/DigitalPebble/behemoth/wiki/Mahout-Commands-for-Different-Processing-Steps)
 

**Seqdumper:**

Here, there is a direct mapping between _Key_ (Cluster ID) and file ID, which makes it easier to relate a file to its cluster.

[Scripts to extract document/cluster mapping](https://github.com/DigitalPebble/behemoth/wiki/Mahout-ID-Extraction-Scripts)

>./bin/mahout seqdumper -i "path to points directory"+/clusteredPoints/part-m-00000 > cluster-points-test.txt  

(here the .txt files are saved locally on hdfs)


