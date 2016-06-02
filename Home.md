Welcome to the SBS_MakefileProject wiki!

## Possible Errors:
1. `The program can't start because libgcc_s_dw2-1.dll is missing` when running *.exe file generated after compiling code. 

**Reason:** On Windows System, C++ code is executed using MinGW. Therefore, it is necessary to mention path of MinGW\bin in the system environment.

**Solution:** Add path - {MinGW_Home}\bin to system environment variables and then execute the EXE file