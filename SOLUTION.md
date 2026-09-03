## Solution Description
*   This MapReduce application extracts and counts the occurrences of URLs within text documents, outputting only the URLs that appear more than 5 times. 
*   The `UrlMapper` utilizes Java's `Pattern` and `Matcher` classes. It processes each line using the regular expression `href="([^"]*)"` to isolate the URL from the HTML attribute. 
*   The `IntSumReducer` aggregates the counts and applies a final conditional filter to ensure only URLs with a total count strictly greater than 5 are written to the context.

## Software Requirements
*   Java (JDK 11+)
*   Hadoop 3.3.6 (MapReduce & HDFS)
*   Google Cloud Dataproc (e2-standard-2 instances)

## The Combiner vs. Reducer Implication
*   In a standard MapReduce job, a Combiner can often mirror the exact logic of the Reducer to optimize network bandwidth. 
*   However, for `UrlCount`, the requirement to filter URLs with a count `> 5` cannot be implemented in the Combiner. 
*   If the Combiner filtered counts locally per node, a URL that appears 3 times on Node A and 4 times on Node B would be dropped by both Combiners. The Reducer would never receive the data, and a valid URL (total count 7) would incorrectly disappear from the final output. The Combiner must strictly sum the values, leaving the threshold filtering exclusively to the global Reducer.

## Performance Analysis
*   **2-Worker Cluster:** 1m12.071s
*   **4-Worker Cluster:** 1m21.753s
*   **Analysis of Surprising Outcomes:** Doubling the worker nodes actually increased the execution time. Because the input dataset consisted of only two files, Hadoop only generated two input splits and two Map tasks. As a result, the two additional worker nodes in the 4-node cluster remained idle during the Map phase. The slight increase in execution time is attributed to the added overhead of YARN resource allocation and JVM startup times across a larger cluster architecture without any added parallelization benefits.