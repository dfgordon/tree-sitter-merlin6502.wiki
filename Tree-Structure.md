# Syntax Tree Structure

## Example Convention

When giving an example, we will display a snip of Merlin code, followed by an S-expression, where the S-expression represents the branch of the syntax tree corresponding to the preceding code.  An "example of an example" is

```s
LABEL1   LDA   #$00
```

```scheme
(operation (label_def (global_label)) (op_lda) (arg_lda (imm (imm_prefix) (num (hex)))))
```

## Tip

The parsing unit tests can be used as a reference.  The unit tests are found in the repository at [tree-sitter-merlin6502/test/corpus](https://github.com/dfgordon/tree-sitter-merlin6502/tree/main/test/corpus).  These show complete syntax trees, as opposed to detached sub-trees.

## Error Nodes

If there is a syntax error, the parser will produce an error node.  The range of the error node should fall within the line where the error occurs.  The node type should not be used to detect error nodes, instead use the error detection function provided by the Tree-sitter API.

*In the following, the possibility of error nodes anywhere in the syntax tree is understood*.

## Root Nodes

The root node of every Merlin file is `source_file`, which is always a sequence of one of six node types: `operation`, `pseudo_operation`, `macro_call`, `program_counter`, `comment`, or `heading`.  Blank lines are allowed, but will not appear in the syntax tree.  The parser accepts any mixture of `LF` or `CRLF` line separators.  Line separators do not appear in the syntax tree.  An example of a level 1 node sequence is:

```scheme
(source_file (heading...) (operation...) (macro_call...)...)
```

where ellipses denote that additional child nodes are possible.  The children of the level 1 nodes are the columns in order:

```scheme
(operation (label_def...) (op_***) (arg_***...) (comment...))
```

However, when analyzing a syntax tree, columns are not central.  If a column is empty the node will be missing, e.g.

```scheme
(program_counter (label_def...))
```

has only column 1, while

```scheme
(operation (op_inx))
```

has only column 2.  For the most part, you should forget about columns.  Instead analyze the node types.

## Label Nodes

Label nodes are given as `label_def` or `label_ref`, depending on whether the label is a definition or a reference.  The child of a label node is either `global_label`, `local_label`, or `var_label`, depending on the type.  Macro names are *not* wrapped in a label, they have their own node type (see [below](#macros)).  Here is some Merlin 16 with labels appearing in various contexts:

```S
LAB1     DEX
         BEQ   LAB1
         EXT   LAB2,LAB3
```
```scheme
(operation (label_def (global_label)) (op_dex))
(operation (op_beq) (arg_beq (label_ref (global_label))))
(pseudo_operation (psop_ext) (arg_ext (label_def (global_label)) (label_def (global_label)) ))
```

Notice if you want to find all label *definitions*, you can simply look for `label_def`.  Counting columns is irrelevant.

## Merlin Special Variables

The `var_label` node type is further broken down if the variable is one of the nine special macro variables `]0` through `]8`.  In particular,

```S
]regular
]0
]1
]9
```
```scheme
(var_label)
(var_label (var_cnt))
(var_label (var_mac))
(var_label)
```

Any of these variables may be, and usually are, wrapped in `label_def` or `label_ref`. However, there are several pseudo-operations that make use of `var_mac` without wrapping it in any label node at all.

Downstream has to prohibit the use of special variables outside a macro's label references.  The parser will, however, respect special variable precedence, for example, a `dstring` written as `]12345]` will not be accepted in a context where special variables are allowed.

## Instructions

Any line containing a processor instruction is wrapped in the `operation` node.  The instruction itself is the first or second child of `operation`, depending on whether there is a label or not.  In the usual case, the instruction is a childless node like

```S
DEX
```

```scheme
(op_dex)
```

However, the parser accepts trailing characters, the same as the original Merlin parser.  If these exist, the node will have a child:

```S
DEX1
```

```scheme
(op_dex (trailing))
```

You can identify any instruction node by the prefix `op_`.

## Instruction Operands

The operand node for an instruction will always be the first sibling to follow it, and will always be named by the prefix `arg_` followed by the mnemonic.  For example,

```S
LDA   8192
```

```scheme
(op_lda) (arg_lda...)
```

## Addressing Modes

The `arg_*` nodes associated with a processor instruction will always wrap an addressing mode node.  The addressing mode will wrap a further node reflecting how the address is specified.  This can be a complicated [expression](#expression-nodes) in general.  In the following examples we use the ellipses to indicate a child node that can take any form an expression can take.  The `mode` nodes that appear are a name that is given to any token that induces an addressing mode.  They are not needed for analysis, but can be useful for highlighting.

The number of modes one needs to account for is reduced because of the fact that Merlin does not make any syntactic distinction between absolute and zero page addresses (the assembler merely has to look at the actual value).  

## Addressing Modes: 6502/65C02

The 65C02 added (ZP) and (ABS,X) relative to the 6502, but these are indistinguishable from (ABS) and (ZP,X) as far as the parser is concerned, so we may take either processor to be the same for parsing purposes.

```S
#$00
#<$00
#>$00
```
```scheme
(imm (imm_prefix) (...))
```

```S
$00
```
```scheme
(addr (...))
```

```S
$00,x
```
```scheme
(addr_x (...) (mode))
```

```S
$00,y
```
```scheme
(addr_y (...) (mode))
```

```S
($00,x)
```
```scheme
(iaddr_ix (mode) (...) (mode))
```

```S
($00),y
```
```scheme
(iaddr_y (mode) (...) (mode))
```

```S
($00)
```
```scheme
(iaddr (mode) (...) (mode))
```

## Addressing Modes: 65816

```S
[$00]
```
```scheme
(daddr (mode) (...) (mode))
```

```S
[$00],y
```
```scheme
(daddr_y (mode) (...) (mode))
```

```S
$00,s
```
```scheme
(addr_s (...) (mode))
```

```S
($00,s),y
```
```scheme
(iaddr_is_y (mode) (...) (mode))
```

```S
ADDR1,ADDR2
```
```scheme
(xyc (...) (...))
```

## Pseudo-Operations

Pseudo-operations are wrapped in a `pseudo_operation` node.  The specific pseudo-instruction is usually a childless node like

```S
ORG
```
```scheme
(psop_org)
```

but there can be a `trailing` node the same as with `operation`.  You can always identify a pseudo-instruction node by the prefix `psop_`.

## Pseudo-Operands

There are a variety of pseudo-operands, but they are always wrapped in a node named `arg_` followed by the mnemonic.  For example,

```S
ORG   $300
```
```scheme
(psop_org) (arg_org...)
```

The children of `arg_*` can be [expressions](#expression-nodes), or any of the following node types:

* `label_def`
* `label_ref`
* `macro_ref`
* `arg_macro`
* `filename`
* `enum`
* `dstring`
* `hex_data`
* `literal`
* `arg_literal`
* `if_char`
* `if_mx`
* `ptr_check`
* `num_str_prefix`
* `var_mac`

The manner in which these appear depends on the specific pseudo-instruction.  You may find it useful to experiment with entering lines of code into [a2kit](https://github.com/dfgordon/a2kit), which will return the syntax tree for the entered code.

## Macros

Macro labels appear in the syntax tree as either `macro_def` or `macro_ref` depending on whether the occurrence defines the macro or references it.  There is only one way to define a macro label:

```S
MYMAC    MAC
```
```scheme
(pseudo_operation (macro_def (global_label)) (psop_mac))
```

The end of the macro definition is marked by

```S
         EOM
```
```scheme
(pseudo_operation (psop_eom))
```

Notice that the start and end are *not* wrapped up together in any higher level structure.  The way nested macro definitions work in Merlin is that `EOM` terminates *all* preceding macro definitions.  Using the alternate lexeme `<<<` does not change the syntax tree.

Macro references appear only in macro invocations, of which there are two forms.  The first form is wrapped in a `macro_call` node.  For example,

```S
         MYMAC ARG1;ARG2
```
```scheme
(macro_call
    (macro_ref (global_label))
    (arg_macro
       (addr (label_ref (global_label)))
       (addr (label_ref (global_label)))))
```

In this form, if the macro label overlaps with a mnemonic, downstream has to do some work to resolve the ambiguity the same way as Merlin.  The next form appears in a psuedo-operation argument:

```S
         PMC   MYMAC ARG1;ARG2
```
```scheme
(pseudo_operation
    (psop_pmc)
    (arg_pmc
        (macro_ref (global_label))
        (arg_macro
            (addr (label_ref (global_label)))
            (addr (label_ref (global_label))))))
```

As usual, using an alternate lexeme like `>>>` for `PMC` does not affect the syntax tree.

## LR Expression Nodes

Expressions are ubiquitous throughout the syntax tree, making up the core of all the address nodes, and many pseudo-operation arguments.  Programmers accustomed to modern precedence rules have to be careful, because unbraced Merlin expressions use left to right precedence unconditionally.  The top level expression will be one of the following node types:

* `num` - simple number
* `pchar` - character that should be translated into its positive ASCII value
* `nchar` - character that should be translated into its negative ASCII value
* `current_addr` - value of the program counter
* `label_ref` - value of the label
* `unary_aexpr` - `+` or `-` followed by another expression
* `binary_aexpr` - arithmetic, logic, or comparison with *left to right precedence*
* `braced_aexpr` - wrapper for further expressions that use standard mathematical precedence

The last three of these can wrap other expressions recursively.

## Standard Precedence Expression Nodes

Expressions inside a `braced_aexpr` obey standard mathematical precedence.  The node type will be one of the following:

* `num` - simple number
* `pchar` - character that should be translated into its positive ASCII value
* `nchar` - character that should be translated into its negative ASCII value
* `current_addr` - value of the program counter
* `label_ref` - value of the label
* `unary_aexpr_prec` - `+` or `-` followed by another expression
* `binary_aexpr_prec` - arithmetic, logic, or comparison with standard mathematical precedence
* `braced_aexpr` - wrapper for further expressions that use standard mathematical precedence

The last three of these can wrap other expressions recursively.

There is probably no reason to retain the suffix `_prec`; we may alias it away in a future release. Then the LR and standard precedence nodes would be the same.

## Precedence and Syntax Trees

In case it was not obvious, once the parser gives you a syntax tree, the precedence problem is solved.  For example, 

```S
{1+2*3}
```
```scheme
(braced_aexpr 
    (binary_aexpr_prec 
        (num (dec))
        (eop_plus)
        (binary_aexpr_prec (num (dec)) (eop_times) (num (dec)))))
```

The fact that the product is inside the sum gives it precedence.