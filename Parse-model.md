> [!NOTE]
> This article is incomplete and probably doesn't make much sense. I might improve it when it has an actual use.

Despite the minimal syntax, simai analyzer still subdivides the parsing structure into different stages - much like the front end of a compiler would. Those stages being
- Lexing and parsing
- Semantic analysis

Overall, the library would refer to the entire process as "deserialization" but in reality, a series of function compositions are taking place on an input to compute the final, in-memory data structure.

During lexing the program produces a parse tree, which is just a data structure that organises tokens of the simai fumen. On its own, the parse tree is useless and carries lots of extra information the fumen isn't originally trying to express. We use the semantic analysis phase to reduce the parse tree into the more semantically rich abstract syntax tree (AST). We pass off the AST as the "deserialized" structure that the deserilisation functions give as output.

Both the parse tree and the AST are relatively "flat" structures, this is with respect to parse trees and AST of actual languages, which utilise a lot more nesting. In reality, rhythm game formats are simply glorified lists with a sum of types as its element. TODO: explain why this is useful information