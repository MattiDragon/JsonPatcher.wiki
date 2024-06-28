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

