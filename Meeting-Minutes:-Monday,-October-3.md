Met with Professor Finkel in his office. Meeting Minutes:

green line above character: means not sure
red line above character: can’t even take a guess

right click adds extra character and its 27 vectors to k-d tree

program already automatically finds a place to divide characters into two so that both are recognizable

to run sample OCR:
make bashevis-i 

ocr 
tells what all parameters mean

if it's H 600, ignore (higher than 600)
-x always use
-i can be used to differentiate between commas and apostrophes (height from baseline)
-A combining marks above and below with the letter as in Hebrew etc
-m If its worse than 1.1 distance away, don’t
-t is print
-these and all the other commands are all in the README

cd fontData (in makefile, those are connected with TIF’s)
.data file
27 vector: numbers between 0 and 1 and then some unicode it maps to 

Run .data file from TensorFlow to get necessary matrices to make predictions on the vectors… make it comparable… in batch mode, instead of nearest neighbor, uses the deep learning algorithm

the Unicode produced is typically three bytes longs

m< means italics
m* means bold
this is all done in postprocessing

do not try to run this on handwritten texts.... yet :)

green in postprocessing means change from an abbreviation, as in t.v. becomes transitive verb

Where to hook in our code:
file kd.c
function *ocrValue(tuple_t tuple)

closestMatch is nearest neighbor search
categorization is a k-d tree
index is which thing in the bucket
BIGDIST is the distance willing to be accepted (higher BIGDIST means that characters which are less of a match are marked as correct instead of questionable or incorrect)
if BIGDIST distance from nearest neighbor is within span, function returns whatever is in the bucket

Suggestion: for training, use nearest neighbor

grep ocrValue *.c to find all files where the OCRvalue is actually found

segment is figuring out where the things are

may need to change some files to use newOCRvalue instead of oldOCRvalue
