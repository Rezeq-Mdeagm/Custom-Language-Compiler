A simple Compiler for a custom language .The compiler contains a parser , scanner,semantics and 3AC converter.

Run instruction:
    Run this commands in Linux terminal
    
        lex myScanner.l 
        
        yacc myParser.y -d 
        
        cc symbol.c lex.yy.c y.tab.c -o compiler -ll
        

## Example

The final version is in `3) 3AC (Final code)`. Give the compiler a program on standard input:

    ./compiler < program.txt

It prints the symbol table and writes the three-address code to `output.txt`.

![A program in the custom language and the three-address code generated for it](docs/images/example.png)
