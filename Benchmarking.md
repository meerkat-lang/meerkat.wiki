# Plan

* Explore what benchmarks from DREAM and other sources can be run in the context of Meerkat
* Understand how the guarantees provided by the Meerkat implementation compare to the various consistency levels provided by DREAM
* Run the subset of DREAM benchmarks with a similar setup to their paper, and compare to the Java implementation of DREAM
* Consider implementing the DREAM protocol(s) in Meerkat for a comparison in the same context

# Progress

The simple increment-in-a-loop functionality from the Benchmarking section of the [[Requirements]] page is implemented.

# Resources

* One source of benchmarks: the [DREAM journal paper](https://re.public.polimi.it/retrieve/e0c31c11-3bae-4599-e053-1705fe0aef77/11311-1059154_Margara.pdf) and its [repository](https://github.com/allprojects/dream-java).  Note that there is an [earlier, shorter DREAM paper](https://dl.acm.org/doi/pdf/10.1145/2611286.2611290) too.