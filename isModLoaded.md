# isModLoaded

This operation determines if another mod is loaded. It allows the following:

* apply a patch file only if another mod is loaded
* apply a patch file only if another mod is not loaded
* write an error to the log if another mod is missing
* write an error to the log if an incompatible mod is loaded
* write normal messages to the log if a mod is loaded or not loaded

Usage:
```xml
<Operation Class="ModCheck.isModLoaded">
    <modName>name of other mod</modName>
    <yourMod>name of the mod, which includes this patch file</yourMod>
    <incompatible>true</incompatible>
    <errorOnFail>true</errorOnFail>
    <customMessageSuccess>some message</customMessageSuccess>
    <customMessageFail>another message</customMessageFail>
</Operation>
```

Only modName and yourMod is mandatory to include. The rest defaults to false or empty. The exception is if errorOnFail is true without any customMessageFail, then a default error will be printed.

The most common usage is to have isModLoaded as the first operation in [PatchOperationSequence](PatchOperationSequence). This mean the rest will only be used if modName is loaded. Turning incompatible on will make the test pass if the mod is not loaded.

Note: Use [FindFile](FindFile) when patching if possible. Do not use [FindFile](FindFile) and isModLoaded right after each other if modName is the same in both as that will only result in double work, hence slower patching.