# Wd - Wp Analysis

The first part of my research, involved an analysis over the Wd(Wikidata) entities and the extraction of different conclusions based on the results. The results showed how many items are in Wikidata but not connected to any of the Wp(Wikipedia) or Wikimedia sites and what are the class level distributions of these items.

In order to analyze Wikidata, the [Wikidata Toolkit](https://www.mediawiki.org/wiki/Wikidata_Toolkit) was used, as recommended by the Wikidata guide. It is a Java based library and its main goal is to make it easy for external developers to take advantage of the data provided by Wikidata in their own applications.

For the analysis the _17.07.2017_ JSON (JavaScript Object Notation) dump file ([20170717.json.gz](http://dbis.informatik.uni-freiburg.de/WELT/20170717.json.gz)) was used to process the whole Wikidata knowledge base. It contained _29,067,330_ Wikidata items and was approximately _13.6 GB_ in compressed size. This file should be extracted in the Analysis - Java Project under the path **Analysis\dumpfiles\wikidatawiki**.

# Execution

The **ItemAnalysis** is the first class that needs to be run. This class provides the Wikidata item analysis and processes the dump file as explained in the thesis. From this part the results **list-of-not-in-wiki-ids.csv** is then used under the path **Analysis\input** for the second step.

The second step consists of the **NotInWikiClassAnalysis** which does an analysis of the classes that are not contained in Wikipedia as explained in the thesis.