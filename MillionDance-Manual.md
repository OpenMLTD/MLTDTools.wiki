WIP

# Description

MillionDance is a tool to export models, character and camera motions from MLTD to their MMD equivalents.

# User Interface

Here are the preview images of MillionDance's user interface.

![Side 1](https://github.com/OpenMLTD/MLTDTools/blob/master/media/images/milliondance-screenshot1.jpg)

![Side 2](https://github.com/OpenMLTD/MLTDTools/blob/master/media/images/milliondance-screenshot2.jpg)

## "Tasks" Group

- "Generate model": enable model conversion.
- "Generate character motion": enable character motion conversion, including facial expressions and lip synchronizations.
- "Generate camera motion": enable camera motion conversion.

## "Input Files" Group

- "Head": the bundle file for the model head. Common file name pattern is `ch_xx###_yyy.unity3d`.
- "Body": the bundle file for the model body. Common file name pattern is `cb_xx###_yyy.unity3d`.
- "Dance": the bundle file for the character motion (the dance). Common file name pattern is `dan_xxxxxx_##.imo.unity3d`.
- "Facial": the bundle file for facial expressions and lip synchronizations. Common file name pattern is `scrobj_xxxxxx.unity3d`. (This file also contains other information, such as the beatmap.)
- "Camera": the bundle file for the camera motion. Common file name pattern is `cam_xxxxxx.imo.unity3d`.

### Common Notations

- `###`: Digits. Their meanings can be costume serial number, idol serial number, or standing position in live, depending on the context.
- `xxx`: English letters. Their meanings can idol abbreviation, or song resource name, depending on the context.
- `yyy`: Costume category. Some variations: `a`, `f`, `###xxx`. This is defined in the costume database so it is more flexible than other fields.

### How to Select the Correct Files

Choosing other files is easy. Let's focus on the head and body bundles. Here denote the common part as `xx###_zzz`.

Notice the serial number `###`. If it starts with 0, this bundle is a common bundle, with mesh and materials. If it starts with 1, this bundle is a material replacement bundle, with materials for replacement only. For example, `ss101_001har` is a material replacement bundle for `ss001_001har`. Inside the game, if the replacement is in effect, the model is rendered as "another look" (ja: アナザー). Not all models have "another look".

To use MillionDance, you must select the common bundle, otherwise the model mesh cannot be found. If you want to use "another look", you can replace corresponding textures in the file system. See [Applying Textures](#Applying-Textures).

It is possible to choose the head from one costume, and the body from another. It is also possible to choose head and body from different idols.

## "Output Files" Group

- "Model": The save location of the converted PMX model. Head and body are combined.
- "Character motion": The save location of the converted character motion (VMD).
- "Camera motion": The save location of the converted camera motion (VMD or MVD).

## "Model" Tab

## "Motions" Tab

# Applying Textures

# Other Notes

Ouput data is tested in MikuMikuMoving (MMM) but not MikuMikuDance (MMD) because the number of frames is huge. It is suggested to use MMM for enhanced performance. Also, some conversion results may fail to display only when the output is used with MMD. Maybe I'll investigate this issue some day.
