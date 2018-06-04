# What it does
FindFile is an operation, which can be used to tell which file to patch.

***

# Why you want to use this
The main reason for using this is game startup time. By far the slowest part of patching is doing XPATH searches, meaning simply put, you can estimate the time spend patching to be the number of XPATH searches. The vanilla approach works, but since it doesn't know which file to patch, it will use one XPATH search on each file to figure out where it is supposed to patch. FindFile can skip "wrong" files without using an XPATH search and with hundreds of files in vanilla alone, FindFile allows your patch file to be hundreds if not thousands of times faster.


***
# Tags
| Tag        | Mandatory | Type   | Description                                      | 
|------------|:---------:|:------:|--------------------------------------------------|
| patchName  | no        | string | Name of patch for log/profiling                  |
| modName    | no        | string | Name of the mod you want to patch                |
| file       | no        | string | Name of the file you want to patch, without path |

If modName or file is skipped, it will be assumed to be true. Skipping both will make the check be true every single time, making the operation pointless.

***
# Example
```xml
<li Class="ModCheck.FindFile">
    <patchName>Modifying room stats</patchName>
    <modName>Core</modName>
    <file>RoomStats.xml</file>
</li>
```