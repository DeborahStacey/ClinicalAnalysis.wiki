Currently, if you run `python3 startMain.py`, `python3 main.py`, or `python3 adHocTesting.py`, it will default connect to the address specified in the `parseCLA.py` file. (**NOTE:** this default is changed by specifing `-h` or `-p` parameters when running on the command line)

**To change the default host and port when using this project, go to:**
`ClinicalAnalysis/ClinicalAnalysisEngine/cautils`

**and open the file:**
`parseCLA.py`

**Once opening parseCLA.py, you will see the following:**
![](http://i.imgur.com/y25vxqL.png)

**Change `hostClientDefault `and `portDefault `to desired values.**

**`hostServerDefault` should probably remain a blank string, unless there is reason to change it.**



**NOTE:** `portDefault` changes what port both the client and the server uses by default