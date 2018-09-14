# REMOVED IN B19

Vanilla made a complete rewrite of the patching code between B18 and B19. As a result, the entire idea behind FindFile will no longer work and it's unfixable.

***


# What it does
FindFile is an operation, which can be used to tell which file to patch.

***

# Why you want to use this
The main reason for using this is game startup time. By far the slowest part of patching is doing XPATH searches, meaning simply put, you can estimate the time spend patching to be the number of XPATH searches. The vanilla approach works, but since it doesn't know which file to patch, it will use one XPATH search on each file to figure out where it is supposed to patch. FindFile can skip "wrong" files without using an XPATH search and with hundreds of files in vanilla alone, FindFile allows your patch file to be hundreds if not thousands of times faster.


***
# Tags
| Tag           | Mandatory | Type   | Description                                      | 
|---------------|:---------:|:------:|--------------------------------------------------|
| [[patchName]] | no        | string | Name of patch for log/profiling                  |
| modName       | no        | string | Name of the mod you want to patch                |
| file          | no        | string | Name of the file you want to patch, without path |

***
# Pass condition

file needs to match the name of the current file and modName needs to match the name of the owner of that file.
If test or modName is not included, that part is skipped, allowing patching all files of a certain name or all files in a certain mod. This can be useful in more complex patch file setup. Skipping both is allowed, but pointless as it pass all files.

***
# Example
```xml
<li Class="ModCheck.FindFile">
    <patchName>Modifying room stats</patchName>
    <modName>Core</modName>
    <file>RoomStats.xml</file>
</li>
```