# CLI Compiler

Built on every push. Download artifact from [the relevant Github Action](https://github.com/Koellewe/logic-app/actions?query=workflow%3A%22Build+CLI+logic+lang+compiler%22). Run so:

```sh
java -jar logic-compiler.jar input.logic
```

Where `input.logic` is the input file. 

# Web

//TODO

**What doesn't work**
- Heroku: Uses Java 1.8 (this project uses 11). Also, setup for a complicated project like this is even more complicated on Heroku.
