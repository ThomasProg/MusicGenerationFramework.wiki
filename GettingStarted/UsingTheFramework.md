# Using The Framework

## The framework

This framework is a collection of multiple libraries. You are not forced to include the libraries you do not want to use.


## Using Prebuilt binaries

### C++ API

1. Download the prebuilt binaries [TODO]
2. Include the headers
3. Link the .lib files to your project
4. Put the .dll files in the same folder as your executable

### Any Language

The different libraries export C functions in DLLs.
It means you can call these functions fron any language.
However, there are different ways to do that depending on the language you use.

Here are some recommended ways for some languages:
- Python:
    - Using [ctypes](https://docs.python.org/3/library/ctypes.html)
- C#
    - Using [DllImport](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.dllimportattribute)

You can also make a specific wrapper libary in the language you want, for easier use.

### Unreal Engine

There is an Unreal Engine wrapper plugin for better user experience.
[TODO]

## Compiling from source

The C++ framework is built with CMake.\
You can use the root CMake Lists.txt to generate a solution containing every project:
```
cmake -B Build/Debug
```
If you only want to include specific projects, just include specific project directories into your own CMakeLists.txt.\
You can then build the projects you want:
```
cmake --build Build/Debug --config Debug --target ParseMidiFileIntensity
```

If you are also using CMake, you can include the framework as a subdirectory and add project dependencies.\
Some examples:
- LoadSingleMIDI
- LoadAllMIDI