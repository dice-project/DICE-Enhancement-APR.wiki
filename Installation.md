Create a directory for APR module. Then use Git or checkout with SVN using the following web URLs.

**https://github.com/dice-project/DICE-Enhancement-APR.git**

**https://github.com/dice-project/DICE-Tulsa.git**

## For Tulsa:

The source code of Tulsa can be found in [DICE-Tulsa](https://github.com/dice-project/DICE-Tulsa).
 
The installation of Tulsa can be found in [run-configuration of Tulsa](https://github.com/dice-project/DICE-Tulsa/blob/master/Doc/Run-Configuration%20of%20Tulsa.pdf).

## For APDR:

### Binary installation
The binary distribution is now available under ./bin/

See the Getting Started section for usage instructions.

### Sources installation and compilation
The source files are now available under ./src/. To compile run,

**cd APDR\src**

**mcc -m APDR.m mainEXP.m IWMaxCallCheck.m IWMaxResTCheck.m ECMaxEntryCheck.m ECMaxUtilCheck.m**

This will generate an APDR.exe binary (Windows).

See the Getting Started section for usage instructions.
