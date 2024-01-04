These step-by-step instructions are intended specifically for the Gelles lab microscopes, but others may find them useful as general guidance
1. Open the project file
1. Code and debug software working in the environment of the project file for the particular microscope.  Make sure hardware-specific VIs are saved in the subdirectory specific for the particular hardware/microscope. 
1. Some DLLs are referenced in multiple VIs; make sure they all reference the same copy of the DLL (e.g., by convention I have ATMCD32D.DLL, which runs the Andor cameras, always stored in C:\Program Files (x86)\BDS2006
look for conflicts, resolve only if necessary
run software from project

build spec destination path give version suffix

build

copy output file from C:\Users\gelles\Documents\Builds\Glimpse to C:\Program Files (x86)\Gelles Lab Software

run as administrator