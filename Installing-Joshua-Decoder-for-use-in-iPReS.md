# Introduction
A critical component within the iPReS middleware framework is the actual machine translation required to do language translation from source to target language(s).
From an early stage it was defined that language translation would be delegated to the popular [Apache Tika](http://tika.apache.org) content analysis and metadata extraction toolkit.
As of Tika 1.6 release, Tika now maintains the functionality to [Language Translation](http://tika.apache.org/1.7/examples.html#Translation) via a number of methods including both WebServices-based e.g. Microsoft/Bing Translation API, Google Translate API, Lingo24 API, and also external systems such as [Joshua Decoder](http://joshua-decoder.org/) and [Moses Machine Translation](http://www.statmt.org/moses/).
This document provides commentary on how the [Joshua Decoder Tika Translation Implementation](https://issues.apache.org/jira/browse/TIKA-1343) has been implemented within the iPReS framework to translate PO.DAAC product metadata from source (English) to target (*foreign) language.

# Prerequisites

 * [iPReS](https://github.com/lewismc/ipres)
 * [Joshua Decoder](http://joshua-decoder.org/)
 * [Apache Tika](http://tika.apache.org)

# Procedure

# Gotchas