# The Language

Assembly language was used to develop much of the commercial software for the Apple II line of computers.  These machines used exclusively the 6502 family of processors: the 6502, 65C02, 65C802, and 65C816.  One popular assembler was Merlin.  There were three major releases: Merlin 8, Merlin 16, and Merlin 16+.  Merlin 8 ran on the 8-bit machines, while Merlin 16 and 16+ ran on the 16-bit Apple IIGS.  Merlin 32 is a cross-assembler that runs on modern operating systems, and was developed independently of the original Merlin.

# The Parser

The parser digests a Merlin assembly language source file and produces a syntax tree.  The strategy for dealing with the different Merlin versions is to take advantage of the fact that they satisfy simple set relations with respect to one another.  In particular, the parser will assume Merlin 16+ and the 65C816 processor are the targets, because this represents the most expansive set.  Any other target will be a subset, where the unsupported syntax nodes are easily identified.
