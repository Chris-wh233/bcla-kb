# Sigar LoongArch64 adaptations

`patches/loongarch.patch` updates the Ant Java source/target level to 1.7, prevents the JNI build from passing x86-specific `-m64` on LoongArch, adds the system `tirpc` headers and library with GNU89 inline semantics, makes the linker reject unresolved symbols, and includes `sys/sysmacros.h` for the Linux device helpers. The resulting native artifact is packaged in both CN and CDC; it is not supplied by the generic upstream Sigar jar.
