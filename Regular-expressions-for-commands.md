### DIM

DIM: Declare a variable

| Regular expression      | Purpose | Example |
|-------------------------|---------|---------|
| `(dim|DIM) \w+\$=\"\w+\"` | Matching variables for string litterals | DIM A$="Hello" |
| `(dim|DIM) \w+=[0-9]{0,8}\.{0,1}[0-9]{1,8}` | Matching variables for numerics | DIM A=4.12|

### LINE
`(line|LINE) \([0-9]{1,4},[0-9]{1,4}\)-\([0-9]{1,4},[0-9]{1,4}\),[0-9]{1,3}` 

