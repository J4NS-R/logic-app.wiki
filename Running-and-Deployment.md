# CLI Compiler

Built on every push. Download artifact from [the relevant Github Action](https://github.com/Koellewe/logic-app/actions?query=workflow%3A%22Build+CLI+logic+lang+compiler%22). Run so:

```sh
java -jar logic-compiler.jar [input] [output...]
```

Where `[input]` is the input `.logic` file. Optionally, further arguments are output file names - 1 per `cmd` in the input file. For example, given the input file:
```
# input.logic
prop var1 -> var2
cmd translate to reserved word variant
cmd convert to DIMACS CNF
```
The following command would be appropriate:
```
java -jar logic-compiler.jar input.logic translation.logic dimacs.cnf
```

Note that at this stage in development `cmd`'s are completely independent of each other and produce independent files. SAT solving for example requires a DIMACS CNF file, but this is handled internally. There is no need to explicitly specify a `convert to DIMACS CNF` command.

If no output file names are specified, the output is printed to `STDOUT`, with each `cmd`'s output separated by a crude `====` line. 

# Web

//TODO

**What doesn't work**
- Heroku: Uses Java 1.8 (this project uses 11). Also, setup for a complicated project like this is even more complicated on Heroku.
