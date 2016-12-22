This is a PoC for a Java implementation of a `MapWithState` operator for Apache Flink similar to one in the Flink Scala API, or in Spark Streaming, but that also allows to specify a state time-to-live: the state for a key will be deleted if it has not been accessed for more than time-to-live milliseconds. That is an approximate warranty, in the sense that it might take a little more time for the state to be deleted. Also the time is interpreted as processing time

## Design overview
TODO

## Example
TODO 

## Limitations
This PoC is just a learning exercise and shouldn't be used in production, because ["Flink currently only provides processing guarantees for jobs without iterations"](https://ci.apache.org/projects/flink/flink-docs-release-1.2/dev/state.html#state-checkpoints-in-iterative-jobs), and in particular "records in flight in the loop edges (and the state changes associated with them) will be lost during failure". This implies that this implementation it's not reliable