The grader can also take `.tar` and `.zip` compressed files as submissions. The grader will then unpack them, and compile the files inside based on the language. For example, `test.zip` and `test.tar` have two files in them, `tri_main.java` and `triangle.java`. If you are using a compressed submission that has Java as the language, you will also have to specify a "main" so the grader knows what class contains the main function. This is not required for other supported languages. Here is an example of a compressed submission json:
```json
{
    "language": "java", 
    "compressed": true,
    "stdout": true,
    "main": "tri_main",
    "tests": {
        "test_basic": {
            "input_filename": "test.txt",
            "expected_output_filename": "test_zip.txt",
            "args": [""],
            "points": 40,
            "points_off_per_wrong_line": 10,
            "max_points_off": 40
        }
    }
}
```
This would work for both `.tar` and `.zip` submissions.   
The files that are taken out of the compressed submission are placed in a temp folder that is created and removed during grading. 