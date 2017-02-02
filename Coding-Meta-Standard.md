This page describes how to properly write code in a consistent manner across the project.

# Spacing
As F# uses spacing for denoting blocks, consistent spacing is required.

**A tab = 4 spaces** Please change your editor settings for F# to enter 4 spaces rather than a \t or other tab character.

# Naming
Names must be meaningful and help put across the purpose of the item while remaining short.

## Variables
**These should be written in lower case camelCase.**

E.g. myVariableName

## Top Level Functions
**These should be written in upper case CamelCase.**

E.g. MyTopLevelFunction

## Files
A file should contain a single module, and **its name should be the name of the contained function with a file extension**.

E.g. For the function MyFunctionName, the file should be MyFunctionName.fs