# Syntax Trees

## Why Syntax Trees

Assembly language is supposed to be particularly easy to parse: column 1 is a label, column 2 is an operation, column 3 is an operand, and column 4 is a comment.  While this is mostly true, an involved assembler like Merlin does have some syntax that can be tricky, especially if we want flexible column separators and widths.  Consider the following code:
```S
LABEL1   PMC    MYMAC 1;2;3    ;explicit macro
                               ;trailing comment
LABEL2   LDA    #{1+2*{8+2*5}}
```
Line 1 is an explicit macro call with an argument.  The space between `MYMAC` and `1;2;3` is not to be considered a column separator.  Line 2 has a comment that is indented.  Whatever white space precedes the comment is to be interpreted as 3 column separators.  The last line has a braced expression, which requires that operator precedence be evaluated.

What a syntax tree does is to replace complex pattern matching with direct matching to a node type.  The parser will also work out operator precedence by grouping operands in a tree.

## S-expressions

S-expressions are a way of writing a syntax tree in textual form.  Given line 1 from the above example, this parser yields the S-expression
```scheme
(pseudo_operation
  (label_def (global_label))
  (psop_pmc)
  (arg_pmc
    (macro_ref (global_label))
    (arg_macro (addr (num (dec))) (addr (num (dec))) (addr (num (dec))))
  )
  (comment (txt))
)
```

Containment of a bracket pair within another bracket pair indicates a child-parent relationship.  For example, since `(txt)` occurs inside the brackets associated with `(comment...)`, `txt` is a child of `comment`.

## Walking the Tree

The specifics of walking a syntax tree depend on the parser API.  This parser is built using [Tree-sitter](https://tree-sitter.github.io/tree-sitter/), which exposes an API that allows you to move a cursor through the tree.  For example, using the WASM binding from TypeScript one might have
```ts
// assume we have `parser` object and code in the string `mycode`
// check the first child of the source file, which could be `operation`,
// `pseudo_operation`, `macro_call`, `heading`, `comment`, or `program_counter`.
const tree = parser.parse(mycode);
const curs = tree.walk();
curs.gotoFirstChild();
if (curs.nodeType=='operation')
  console.log('first line is an operation');
```
Applications will often make use of a standard function to walk the whole tree using cursor functions.  As an example, [vscode-language-applesoft](https://github.com/dfgordon/vscode-language-applesoft) does it like this:
```ts
	walk(syntaxTree: Parser.Tree,visit: (node: Parser.TreeCursor) => WalkerChoice) {
		this.depth = 0;
		const curs = syntaxTree.walk();
		let choice : WalkerChoice = WalkerOptions.gotoChild;
		do {
			if (choice == WalkerOptions.gotoChild && curs.gotoFirstChild()) {
				this.depth++;
				choice = visit(curs);
			}
			else if (choice == WalkerOptions.gotoParentSibling && curs.gotoParent() && curs.gotoNextSibling()) {
				this.depth--;
				choice = visit(curs);
			}
			else if (choice==WalkerOptions.gotoSibling && curs.gotoNextSibling())
				choice = visit(curs);
			else if (curs.gotoNextSibling())
				choice = visit(curs);
			else if (curs.gotoParent()) {
				this.depth--;
				choice = WalkerOptions.gotoSibling;
			}
			else
				choice = WalkerOptions.exit;
		} while (choice!=WalkerOptions.exit);
	}
```
Note that the visit function will generally need to be bound to some class of which `walk` is a member, in order to pass information out of the function.  In particular, you will have something like
```ts
this.walk(tree,this.visit_node.bind(this));
```