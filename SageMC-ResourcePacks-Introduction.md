# Creating a resourcepack:

Before you can start putting a resource pack in SageMC, you first have to create a resource pack yourself.
Download the example pack, we have already prepared the basic textures and maps for you.
From here we go through the steps tutorial of how to import and finally upload a model in SageMC.

## Needs:
- A model program:
  - [Blockbench](https://www.blockbench.net/) (We use).
- A file editing program:
  - [VisualStudioCode](https://code.visualstudio.com/) (We use)
  - [Notepad](https://apps.microsoft.com/store/detail/windows-notepad/9MSMLRH6LZF3) (We use)
  - [Notepad++](https://notepad-plus-plus.org/downloads/)

## Lets start:
1. Download the example pack [here](https://github.com/SageMC-Development/SageMC-Docs/blob/main/examples/SageMC_Example_Pack.zip).
2. Navigate to: **File Explorer**.
3. Go to: **downloads**.
4. Right click on the file: `SageMC_Example_Pack.zip`.
5. Click on: **Extract all**.
6. Open the folder: `SageMC_Example_Pack`.

*You should now see this.*

![](https://github.com/SageMC-Development/SageMC-Docs/blob/main/rp_example_download.png?raw=true)

7. Copy the folder. (Select and press CTR-C)
8. Ingame press: `ESC -> Options -> Resource Packs -> Open Pack Folder`.
9. Paste the folder. (CTR-V)
10. You can now enable the empty pack.

## Inserting your model:
If you want a detailed instruction on how to make one, we have an explanation with [[blockbench]] here.
<details>
<summary>Importing as a item.</summary>
<br>

1. In blockbench: `File -> Export -> Export Block / Item Model`

2. A window will open, navigate to the example plugin: `SageMC_Example_Pack -> assets -> minecraft -> models -> item`

3. Save your file as `ITEM_NAME.json`.

The file is now saved and automatically updated in your pack. If you selected golden_hoe.json your model will now be on a golden hoe.
</details>
<details>
<summary>Importing as a block.</summary>
<br>

1. In blockbench: `File -> Export -> Export Block / Item Model`

2. A window will open, navigate to the example plugin: `SageMC_Example_Pack -> assets -> minecraft -> models -> block`

3. Save your file as `BLOCK_NAME.json`.

The file is now saved and automatically updated in your pack. If you selected stone.json your model will now be on a stone.
</details>

To update the pack ingame press: `F3 + T` ingame. (Reload resource packs)

## Articles on this topic:
- [Introduction](https://github.com/SageMC-Development/SageMC-Docs/wiki/SageMC-ResourcePacks-Introduction)
- [Commands](https://github.com/SageMC-Development/SageMC-Docs/wiki/SageMC-ResourcePacks-Commands)
- [Signs](https://github.com/SageMC-Development/SageMC-Docs/wiki/SageMC-ResourcePacks-Signs)
- [Editor](https://github.com/SageMC-Development/SageMC-Docs/wiki/SageMC-ResourcePacks-Editor)
