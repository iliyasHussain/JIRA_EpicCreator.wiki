**Objective**: As per the Compat-suite Team's SOP, we needed to tag EPICs to all the bugs that we logged for a particular application. However to tag an EPIC, the same must be created first. Now creating EPIC JIRAs for ~3000 apps in the catalog is a tedious, time consuming task. To overcome this challenge I came up with the idea to automate creation of EPICs. This will help us save time by ~4 hours/sprint cycle.

**Tasks to be accomplished by the script:** 
* Navigate to JIRA website and login successfully.
* Fetch the required app name, ASIN etc. from the provided 'testData.xlsx' sheet.
* Continue to execute the script until EPICs are created for all provided apps. 

**Consumers of this script:**
*Any member of the Compat-suite team who is assigned with the task of EPIC creation during the test planning phase can use this script.

**Note**:
This tool has been deprecated and is no longer in use!!