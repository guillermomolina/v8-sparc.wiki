This is a port of v8 to SPARC cpus. 
The Assembler and MacroAssembler are ported from the jdk.
I do this to compile:


gmake -f Makefile.prueba -j 128 disassembler=on sparc.debug 

If ok, generates: 
out/sparc.debug/prueba

