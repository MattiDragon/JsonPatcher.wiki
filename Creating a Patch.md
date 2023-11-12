# Creating a Patch
This page explains the steps to creating a basic patch.

## Obtaining the Pack
The first step to create a patch is to create a data- or resourcepack.
There are many approaches on how to do this depending on your needs.
- For mod developers: You can use `src/main/resources` with `data` and `assets` folders as your pack. 
- For kubejs users: You can use the kubejs built-in pack system. Their wiki should document this.
- For other modpack developers: You can use a global datapack mod like [Open Loader](https://modrinth.com/mod/open-loader)
- For other users: You can create a datapack in the `datapacks` folder of your world following [this guide](https://minecraft.wiki/w/Tutorials/Creating_a_data_pack),
or you can create a resourcepack following [this guide](https://minecraft.wiki/w/Tutorials/Creating_a_resource_pack).

## Creating the Patch Folder
After you've got yourself a pack, create a folder called `jsonpatch` in your namespace.
The path should look something like this: `data/mypack/jsonpatch/`.
This is where you will place your patch files.

## Creating the Patch File
To create a patch, create a file ending in `.jsonpatch` in your `jsonpatch` folder.
This is where you will write your code. If you are creating files through Windows explorer, 
make sure to enable file extensions to make sure that the extension is correct.

## Adding Metadata
The first thing you should do is add metadata to your patch. 
This will let JsonPatcher know what your patch is for and how to apply it.

Open the file with the editor of your choice (I recommend vscode for datapack development, but any text editor will do).
At the top add the following line:
```py
@version 1;
```
This is required to let JsonPatcher know what version of the language you're using. 
Currently only version 1 is supported, but this can change in the future.

Next, add a target selector. Thís is an example of a simple selector. See the [Metadata](Metadata) page for more information.
```py
@target "minecraft:recipes/stick.json";
```

Now your patch will apply to the stick recipe, but it won't do anything yet.
To change that you need to add some code. Here I change the output of the recipe to 2 sticks instead of 4.
```py
@version 1;
@target "minecraft:recipes/stick.json";

$result.count = 2;
```
The rest of the wiki should explain how to do most things in patches. 
If you have any questions, feel free to ask in our [discord server](https://discord.gg/26T5KK2PBv).