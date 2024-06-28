# Metapatches
Metapatches are patches that instead of patching files, create and delete them.
They are useful dynamically generated content as well as more high level edits.
Metapatches apply before normal patches do. They have separate priority sorting.

## Creating a Metapatch
Metapatches are created by adding the `@metapatch` tag to a patch.
```py
@metapatch
```
Metapatches usually don't have a target, but they can have one.
If they apply both as a metapatch and a normal patch.
An example of a metapatch can be found [here](https://github.com/MattiDragon/JsonPatcher/blob/1.20.1/src/test/resources/data/jsonpatch/jsonpatch/meta.jsonpatch).

## The library
Metapatches have a special `metapatch` library available.

### Module `metapatch`

*Available at `"metapatch"`*

A special library available to metapatch patches.
Provides tools to create, query and remove files on a higher level.


#### Function `metapatch.createFile`

*Definition: `(path: string, content: any) -> void`*

Creates a file at the specified path with the specified content, converted to json.


#### Function `metapatch.deleteFile`

*Definition: `(path: string) -> void`*

Deletes the file at the specified path.


#### Function `metapatch.deleteFiles`

*Definition: `(path: string | array | object) -> void`*

Deletes files matching the specified target selector.
The syntax of the selector is the same as is used in the `@target` metadata.


#### Function `metapatch.getFile`

*Definition: `(path: string) -> object`*

Reads the file at the specified path and returns its content as json.

