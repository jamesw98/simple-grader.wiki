If you want to have the input for a student submission randomized, you can do this, assuming you provide a generator executable and reference solution executable. I wrote a random input generator for a class project I had this semester. The project was writing a simplified FORTH interpreter in Haskell. I wrote a generator program in Python called `forth_generator.py` (invoked `./forth_generator.py <file to write to>`) which writes psuedo random forth instructions to a file called `input.txt` since that is the required input file name for the assignment. I made a copy of my solution's executable and renamed it to `p2_ref`, which outputs to `output_ref.txt`. If you have your generator file and your reference solution you can set up the json info file like this:  
```json
{
    "language": "haskell",
    "stdout": false,
    "student_output": "output.txt",
    "generator_info": {
        "generator": "forth_generator.py",
        "generator_args": ["input.txt"], 
        "reference_solution": "p2_ref"
    },
    "tests": {
        "test_basic": {
            "input_filename": "input.txt",
            "expected_output_filename": "output_ref.txt",
            "points": 250,
            "points_off_per_wrong_line": 10,
            "max_points_off": 250
        }
    }
}
```  
The key things here are:  
* The output of your generator is `input_filename`
* Both the generator and reference solution are executable<sup>1<sup>

Sadly since I am using an assignment to test this, I cannot put my code in this repo, but I am working on similar test case that can be made public

***
1 Or if the generator is a Python file, has the shebang line