The the student submission expects commandline arguments, the grader can handle that.
To pass arguments you can simple add the `args` key to each test in the json file. Here is an example:  
(in this example, the input file is also the filename that is being passed to the student submission, this is the case with a lot of my test json files)
```json
...
    "test_basic": {
            "input_filename": "test.txt",
            "expected_output_filename": "test.txt",
            "args": ["test.txt"],
            "points": 40,
            "points_off_per_wrong_line": 10,
            "max_points_off": 40
    },
...
```
In this example, `test.txt` will be passed as a command line argument to the student's submission. 
### Multiple Tests
If you want to have more than one test per run, you can construct your json file like this:  
```json
{
    "language": "c", 
    "stdout": true,
    "tests": {
        "test_basic": {
            "input_filename": "test.txt",
            "expected_output_filename": "test.txt",
            "args": ["test.txt"],
            "points": 40,
            "points_off_per_wrong_line": 10,
            "max_points_off": 40
        },
        "test_ryan": {
            "input_filename": "test_2.txt",
            "expected_output_filename": "test_2.txt",
            "args": ["test_2.txt"],
            "points": 90,
            "points_off_per_wrong_line": 10,
            "max_points_off": 90
        },
        "test_gman": {
            "input_filename": "test_3.txt",
            "expected_output_filename": "test_3.txt",
            "args": ["test_3.txt"],
            "points": 90,
            "points_off_per_wrong_line": 10,
            "max_points_off": 90
        }
    }
}
```
This json file (`examples/args_test.json`) with the corresponding txt files and the c file that this was made to grade (`examples/args_test.c` and `examples/args_test_wrong.c`) are included in this repo. The output will look like this: 
```
Tests to be run:
0. test_basic
   Points: 40
   Input File: test.txt
1. test_ryan
   Points: 90
   Input File: test_2.txt
2. test_gman
   Points: 90
   Input File: test_3.txt

========== Running test: test_basic ==========

No errors! Congratulations!

Your score: 40/40
Your percent: 100.0%

========== Running test: test_ryan ==========

No errors! Congratulations!

Your score: 90/90
Your percent: 100.0%

========== Running test: test_gman ==========

No errors! Congratulations!

Your score: 90/90
Your percent: 100.0%

========== Results of All Tests ==========

Your score 220/220
Your percent 100.0%
```