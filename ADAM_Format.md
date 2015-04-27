# ADAM Format

![ADAM Format](images/adam.format.png)


## Avro source

The [ADAM project](https://github.com/bigdatagenomics/adam/) is a genomics processing engine and specialized file format built using Apache Avro, Apache Spark and Parquet.

For MGL804, we're only interested in ADAM's file format (or data model) which can be found as a separate project called [BDG-Formats](https://github.com/bigdatagenomics/bdg-formats/). This project can be added as a maven dependency.

Here is a direct link to the [BDG-Format's Avro source](https://github.com/bigdatagenomics/bdg-formats/blob/master/src/main/resources/avro/bdg.avdl). This Avro file can be used to generate a model layer in Java.
