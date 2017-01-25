# Our Progress
Due to the difficulties in testing Sugar Labs as a whole, We decided to focus on a select few activities for Sugar-Labs. The activity that we used for our initial round of test cases was the calculator activity.  

## Testing the Calculator Activity
The calculator activity uses a number of different python files to give its full functionality. One of the most important files is the file functions.py, which will perform various functions for the activity. We decided to test a variety of the functions in the file to verify that it is in working order.  

### Problems and Our Responses
We experienced a number of issues with various dependencies assumed to be present in Sugar Labs. This was solved by acquiring the necessary modules through Ubuntu's package manager. The problems did not stop there. Additional configuration was required before the calculator activity could be run, however we were unable to do this without modifying the source code itself. Due to this, we refined our testing from an individual activity to the files the activity utilized to provide its functionality.   