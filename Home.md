# How to use Blender QC Generator

#### Blender QC Generator requires that you also have [Blender Source Tools](https://steamreview.org/BlenderSourceTools/) installed!

1. When you're done with your model, set up everything you want as a separate SMD/DMX in its own collection.

![](https://owo.sh/2FGrytM.png)

2. Click on <kbd>Find Engine Path</kbd> in the **QC Generator** section of the **Properties Editor**'s **Scene** tab.

![](https://owo.sh/6k1Ezdd.png) ![](https://owo.sh/2d4BzGE.png)

> ###### The above image shows sample output for a blend file with path `E:\Files\lever\lever\swarm\content\fstop\models\props_generic\television03\television03.blend`

This will set the following options for Source Engine Export and QC Generator:

| Option           | Path                                                                                            |
|------------------|-------------------------------------------------------------------------------------------------|
| **Your .blend File** | `<root folder>\content\fstop\models\props_generic\television03\television03.blend` |
| Engine Path      | `<root folder>\game\bin`                                                           |
| Game Path        | `<root folder>\game\fstop`                                                         |
| MDL Name         | `props_generic\television03.mdl`                                                                |
| CD Materials     | `models\props_generic`                                                                          |

3. Set up your SMD/DMX models with Blender Source tools an export them all.

![](https://owo.sh/5qMusPS.png)

4. Set the parameters of your QC to generate and then click <kbd>Write QC</kbd>

![Set parameters under "QC Generator" section of Scene tab of Properties Editor.](https://owo.sh/4DNbqVw.png)

5. If you have `Open in Text Editor` checked then the generated QC file will open in a Blender text editor. If there is no Blender text editor on your screen, the largest area (usually the 3D view) will be changed to a text editor.

![](https://owo.sh/wfP9f8h.png)

6. If you have `Automatically Overwrite File` checked then the QC file will be saved for you automatically.

![](https://owo.sh/2U9NpdD.png)

7. You can then simply click on the QC file under the `Source Engine QC Compiles` section.

![](https://owo.sh/A9Ng1Z1.png)

8. Congratulations, you've just fully compiled an MDL file!