These step-by-step instructions are intended specifically for the Gelles lab microscopes, but others may find them useful as general guidance
1. Open the project file on the target microsocpe.
1. Resolve any conflicts, paying careful attention that the VIs used come from the correct source directory.
1. Test-run the software within the project using the Start!.vi.  Fix any problems (broken run arrows) that arise.  These typically involve:
> * Confirming that typedef substitutions are correct
> * Re-linking to typedefs (using that right-click menu option)
> * Re-linking DLL calls (use the "configure" right-click menu option and just say "OK").
1. Make any needed modifications to the code.  
If new hardware-specific VIs are created, make sure they are 
saved in the subdirectory specific for the particular hardware/microscope. 
1. Test run again and fix as needed.
1. Update the version number VI.  Open the build configuration and 
give the destination file a version-specific name.
1. Some DLLs are referenced in multiple VIs; make sure they 
all reference the same copy of the DLL (e.g., by convention I have ATMCD32D.DLL, which runs the Andor cameras, always stored in C:\Program Files (x86)\BDS2006).
look for conflicts, resolve only if necessary
1. Build
1. Copy output .LLB from C:\Users\gelles\Documents\Builds\Glimpse to C:\Program Files (x86)\Gelles Lab Software
1. Run LLB as administrator, fix any things that need fixing 
(look for broken arrows again) and save.