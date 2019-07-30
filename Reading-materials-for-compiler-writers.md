# Vulkan 
* 

# SPIR-V
* [Spec](https://www.khronos.org/registry/spir-v/specs/unified1/SPIRV.html)

# IR
* http://sro.sussex.ac.uk/7576/1/Stanier%2C_James.pdf 
* Intermediate Representations in Imperative Compilers: A Survey

# Optimization

> For a start you're probably better off focusing on simpler and more classical optimizations with a high bang per buck, like (sparse conditional) constant propagation, dead code elimination, rewrite systems for peephole optimizations, inlining, etc. -- unfortunately I don't have a great unified resource for this on hand. I learned a lot by spelunking in LLVM (source code and docs), but that entails learning enough LLVM internals and is therefore a bit slow and tainted. On the other hand, many of these optimizations are conceptually simple (on SSA form) and the key is having an IR that makes them so trivial. In that sense, looking an established project like Cranelift or LLVM for overall IR design could be helpful.
@rkruppe
