FinesSE.Launcher is a console application that processes a test without a FitNesse framework. The Launcher app uses the same configuration file and so behaves except results are not propagated into FitNesse. 

## Parameters:

**-f file**


A path to a single test file. This file will be processed including all defined actions and assertions the file contains.

**-t format**


A format of input data. A processed file must be in this format. 


Following formats are supported:


* FitNessePSV (FitNesse pipe-separated values)
* FitNesseTable (FitNesse table format)
* SeleneseTable (Selenese table format)

**-e outputfile**


A path to an output file to be created. Test results will be placed right there. 