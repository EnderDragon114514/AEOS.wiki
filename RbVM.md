# RbVM Instruction
I don't have too many things for it,but here is a manual:
```plaintext
Rubidium Assembly User Manual
For Rubidium Assembly on AEOS rolling update
By Lithium4141  
(C) 2022~2026 Lithium Project LLC  

-------- Data Types  
1 - int  
2 - char  
3 - float  
4 - string  

-------- Basic Operations  
set (stack_id) value (type:int,char,float) – Write data to a specified memory stack  
copy (stack_id_source) (stack_id_output) (type:int,char,float) – Copy data from a memory stack  
convert (stack_id_source) (source_type:int,char,float) (stack_id_output) (target_type:int,char,float) – Convert data type  
plus (stack_id_a) (stack_id_b) (stack_id_output) (type:int,char,float) – Addition  
minus (stack_id_a) (stack_id_b) (stack_id_output) (type:int,char,float) – Subtraction  
times (stack_id_a) (stack_id_b) (stack_id_output) (type:int,char,float) – Multiplication  
divide (stack_id_a) (stack_id_b) (stack_id_output) (type:int,char,float) – Division  
mod (stack_id_a) (stack_id_b) (stack_id_output) – Modulo (remainder)  

--------- Advanced Operations  
get (stack_id) (type:int,char,float) – Get input from the user  
put (stack_id) (type:int,char,float) – Output content  
if (condition) (do_if_true) (do_if_false) – Conditional if statement  
while (condition) (do_if_true) – While loop  
exec (string_stack_id) – Execute a shell command line  
nop (no operations) – No operation (ignores the rest of the line; can be used for comments)  
end (end program) – End the program  

--------- String Operations  
sset (stack_id) string – Write a string to a specified memory stack  
scopy (stack_id_source) (stack_id_location) – Copy a string from a memory stack  
sget (stack_id) – Get a string input from the user  
sput (stack_id) – Output a string  
splus (stack_id_a) (stack_id_b) (stack_id_output) – Concatenate strings  
ssize (stack_id) (stack_id_output) – Get the length of a string  

--------- Condition Checks (cannot be used alone; must be used with if, while, etc.)  
(type:int,char,float) (stack_id_a) equ (stack_id_b) – If data in stack a = data in stack b  
(type:int,char,float) (stack_id_a) grt (stack_id_b) – If data in stack a > data in stack b  
(type:int,char,float) (stack_id_a) les (stack_id_b) – If data in stack a < data in stack b  
(type:int,char,float) (stack_id_a) neq (stack_id_b) – If data in stack a ≠ data in stack b  

--------- Sections(Maximum 16 lines and 64 chars per line)
section create <id> - Create a section
section end - The end of definition to the section
section run <id> - Execute a section

--------- Externals
loadlib <library_name> <function> - Load a function from a library

--------- Memory Stack Space  
0–127 – int, char, float memory  
128–192 – string memory
1-4 - Section memory
```