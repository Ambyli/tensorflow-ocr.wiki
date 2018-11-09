Completed:

Parsing the .data file from the t.py file itself

Creating a list of integer values from the given character values for the training

Creating the list of 27-d tuples using parsing

Feeding these as numpy lists into tensorflow

Testing the TensorFlow on both the kafka.data (97.5% accuracy) and bashevis.data (99.2% accuracy)

Fixed bug with the kafka-t command in Makefile

To Do:

Compile a list of correct values for the test cases (alternately, we could compare the output from TensorFlow from the t.py 
file against the make kafka-b output)

Create a new command in the Makefile that not only parses the data but also runs the t.py file

Add additional data points into the kafka.data file