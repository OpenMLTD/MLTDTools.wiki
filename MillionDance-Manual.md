WIP

# Description

MillionDance is a tool to export models, character and camera motions from MLTD to their MMD equivalents.

# User Interface

Here are the preview images of MillionDance's user interface.

![Side 1](https://github.com/OpenMLTD/MLTDTools/blob/master/media/images/milliondance-screenshot1.jpg)

![Side 2](https://github.com/OpenMLTD/MLTDTools/blob/master/media/images/milliondance-screenshot2.jpg)

## "Tasks" Group

- **Generate model**: enable model conversion.
- **Generate character motion**: enable character motion conversion, including facial expressions and lip synchronizations.
- **Generate camera motion**: enable camera motion conversion.

## "Input Files" Group

- **Head**: the bundle file for the model head. Common file name pattern is `ch_xx###_yyy.unity3d`.
- **Body**: the bundle file for the model body. Common file name pattern is `cb_xx###_yyy.unity3d`.
- **Dance**: the bundle file for the character motion (the dance). Common file name pattern is `dan_xxxxxx_##.imo.unity3d`.
- **Facial**: the bundle file for facial expressions and lip synchronizations. Common file name pattern is `scrobj_xxxxxx.unity3d`. (This file also contains other information, such as the beatmap.)
- **Camera**: the bundle file for the camera motion. Common file name pattern is `cam_xxxxxx.imo.unity3d`.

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

- **Model**: The save location of the converted PMX model. Head and body are combined.
- **Character motion**: The save location of the converted character motion (VMD).
- **Camera motion**: The save location of the converted camera motion (VMD or MVD).

## "Model" Tab

- **Motion source**: The source of the motion that the converted model uses. "MLTD" is for the motions MillionDance converts, and "MMD" is for those made in MMD/MMM ("ordinary VMDs", e.g. the files downloaded from BowlRoll). For the time being these two options are *not compatible*. Generating character motion from the model will force choosing "MLTD" as motion source.
- **Scale model to normal PMX size**: Whether to scale the model to normal model sizes in MMD, or keep the original size (in Unity; ~12.5x ordinary MMD models). Usually this should be selected.
  - **Consider idol height**: Whether to consider idol height in scaling. If selected, the models will be scaled according to the set height like in real game. Otherwise all converted models will have the same height. The standard height (original height of the model) is 1.60m (~5.25ft).
- **Translate bone names**: Whether to translate bone names in generated model to TDA-styled names. Usually this should be selected in order to use the model for other MMD projects. Unselect this option to debug the bone names.
- **Append leg IK bones**: Whether to append IK bones to the legs. Should be selected if you want to use the model in ordinary VMDs because they often include IK motions. *This option is incompatible with motion source set to "MLTD".*
- **Fix center bones**: Whether to fix the semi-standard center bones hierarchy. Should be selected if you want to use the model in ordinary VMDs because otherwise you cannot correctly rotate the model's upper body. *This option is incompatible with motion source set to "MLTD".*
- **Convert T-pose**: Whether to convert the model's standard T-pose to TDA-styled "A-pose" (arms stretching to lower left and lower right). Should be selected if you want to use the model in VMDs for TDA models. You can also unselect this option, and manually set the arms' angle in PMX Editor. But remember, the bone information affects data in character motion. *This option is incompatible with motion source set to "MLTD".*
- **Append eye bones**: Whether to append eye bones (left, right, and both) to the model. Should be selected if you want to use the model in ordinary VMDs because they use eye bones to move the eyes. However this option is not perfect because MLTD seems to use UV morph instead of bones to control eye movements. *This option is incompatible with motion source set to "MLTD".*
- **Hide Unity-generated bones**: Whether to hide the bones generated by Unity in some tools' (e.g. PMX Editor, MMD, MMM) preview mode. If unselected, all bones will be visible in the editor and that will be a mess.
- **Translate facial expression names**: Whether to translate the facial expression names to TDA-styled names. Similar to the option for bone names. Usually this should be selected in order to use the model for other MMD projects. Unselect this to debug facial expressions.
- **Import physics**: Whether to convert the physics information in MLTD model to the internal physics information system in PMX. Currently it works but the result is not very accurate. If you are a skilled modeler, you should better rebuild these physics information yourself using other tools. This feature is experimental.

## "Motions" Tab

# Applying Textures

# Other Notes

Ouput data is tested in MikuMikuMoving (MMM) but not MikuMikuDance (MMD) because the number of frames is huge. It is suggested to use MMM for enhanced performance. Also, some conversion results may fail to display only when the output is used with MMD. Maybe I'll investigate this issue some day.
