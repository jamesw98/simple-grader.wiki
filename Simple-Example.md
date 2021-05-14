This is a simple example of how to setup a simple grading script and run it on one submission.  
Start by writing a JSON file with info on grading, here is a simple template (`examples/test.json` in this git repo):  
```json
{
    "language": "python", 
    "total_points": 110, 
    "stdout": true, 
    "tests": { 
        "test_basic": {
            "input_filename": "test_file_1.txt", 
            "expected_output_filename": "exp_output_1.txt", 
            "args": ["test_file_1.txt"], 
            "points": 110, 
            "points_off_per_wrong_line": 10, 
            "max_points_off": 100 
        }
    }
}
```
This file has the minimum required data if the program you are grading takes input from a file, whose name is passed in `stdin` (currently the only supported means of input). This specific test json was written for the `examples/string_fun_*.py` files, which are in this repo. These files output to `stdout`, so the grader captures that and compares the output to the file `examples/exp_output_1.txt`. Run the grader with a command formatted like this:  
```
./grader.py <student source code> <json file name> 
```  
Output looks like this, depending on if you run the correct or wrong string fun file:  
**Correct**
```
Tests to be run:
0. test_basic
   Points: 110
   Input File: test_file_1.txt

========== Running test: test_basic ==========

No errors! Congratulations!

Your score: 110/110
Your percent: 100.0%

========== Results of All Tests ==========

Your score 110/110
Your percent 100.0%
```
**Wrong**
```
Tests to be run:
0. test_basic
   Points: 110
   Input File: test_file_1.txt

========== Running test: test_basic ==========

Error Line #5 -10 points
Input:    reverse cat
Expected: cat reversed is: "tac"
Received: cat reversed is: "cat"

Error Line #9 -10 points
Input:    occurenceof A attack
Expected: "A" occurs 0 times in "attack"
Received: "A" occurs 1 times in "attack"

Error Line #10 -10 points
Input:    occurenceof a attack
Expected: "a" occurs 2 times in "attack"
Received: "a" occurs 3 times in "attack"

Your score: 80/110
Your percent: 72.73%

========== Results of All Tests ==========

Your score 80/110
Your percent 72.73%
```  
When a mismatched line is found, the grader will display the input that caused that line, the expected output, and the output from their program.