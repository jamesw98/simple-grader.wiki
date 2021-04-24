If submissions take compilers flags, such as compiling with `gcc -lm` to make use of the `math.h` library in C, you can simply include a `flags` field in the top level of the `json` input file, like so:
```json
{
    "language": "c",
    "stdout": true,
    "flags": ["-lm"],
    "tests": { 
        ...
    }
}
```  
This is a snippet of `flags_test.json`, which is in the `examples` folder in this repo. This test was made to be run against `math.c`