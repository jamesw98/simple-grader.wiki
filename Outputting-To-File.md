If you would rather output to a file instead of `stdout` you can use the `-f` flag, like below:
```
./grader.py -f flags_test.json math.c
```  
This is written to `stdout`:  
```
Grading: math.c, outputting to: math.result.txt
```
The default output file is: `<submission name>.result.txt`