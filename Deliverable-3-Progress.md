# Automated Testing Framework

At the moment, our automated testing framework is fully functional and we have a set of five test cases. This took a great deal of effort, as we had to spend a lot of time digging through python APIs to find the various methods we needed to approach this efficiently. At the moment, we are confident in our product, though there is still plenty to expand upon.

## Plans for the future
In the future, we plan to change the way that a pass or fail is determined. Currently, runAllTests.py simply does an equivalence check between the expected result and the actual result. In the future, we would like to have runAllTests.py write out the expected and actual outputs to two files, and use the shell command diff to determine whether or not the results are equivalent. The benefit of this added versatility in the testing procedure. With this approach – versus the current approach – we can not only check for equivalence between numeric values, but we can also check for the proper exceptions being raised. And example of checking for the desired exceptions being raised is this:  

        √-1  

This should result in a ValueError. More specifically, a math domain error. With the aforementioned equivalence check, we could test for this. The current implementation lacks this ability however. Making this change and increasing the range of test cases is our next task for this project.