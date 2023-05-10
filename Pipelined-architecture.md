* The Pipe and Filter architecture is inspired by the Unix technique of connecting the output of an application to the input of another via pipes on the shell.
* Many systems are required **to transform streams of discrete data items**, from input to output. Many types of **transformations occur repeatedly** in practice, and so it is desirable to create these as **independent, reusable parts, Filters**. (Len Bass, 2012)
* The pipe and filter architecture consists of **one or more** data sources. 
* The data source is connected to data filters via pipes. 
* Pipes serve to connect, transfer, and buffer data between the other components, from one component upstream to one that is downstream. 
  * Additionally, pipes also synchronize the activity of neighboring filters.
  * A pipe has a single source for its input and a single target for its output. It preserves the sequence of data items, and it does not alter the data passing through.
* Filters are self-contained data processing steps that perform a transformation function on data. 
  * It receives data from a pipe upstream, 
  * transforms the data, then 
  * sends the transformed data to the pipe downstream. 
  * They can also run concurrently and are not dependent. 
  * The output of one filter is the input of another, hence, the order is very important.
* The final data is received at a Data Sink