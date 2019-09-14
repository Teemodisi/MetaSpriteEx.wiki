You can use specially named layers and frame tags to make MetaSprite perform certain special actions in the importer. Those features are called **metadata feature**. Example of an aseprite file using several metadata features:

## 1. Commenting

You can comment out frame tags, **layer group** or layers by prefixing the name with `//`. Those frame tags and layers are ignored during the import.
但被注释的图层组，它的组内的图层不会被忽略，只是被忽略了**被分级**，它的子图层会被分配到它的父图层组上。
这样是为了满足可能在美术工作中，需要收起来部分散件的需求。
e.g.
[[https://github.com/Teemodisi/MetaSpriteEx/raw/master/Images/Comment.jpg]]

## 2. Frame Tag Properties

You can add certain properties to a frame tag like `tagName #prop1 #prop2 ...`. 

Currently there is only one `#loop` property used for frame tag, which make the generated animation clip loop.

## 3. Meta Layer

Any layer that begins with `@` symbol is considered a **meta layer**. A meta layer's content is excluded in the atlas generation, and it's content is interpreted by the action it specifies. For example:

* `@transform()` layer controls the position of child object named `EffectPosition`.
* `@boxCollider()` layer manipulates the size and position of BoxCollider2D component of child object `AttackArea`, according to the pixel area each frame.

To be more precise, a valid meta layer's name is in either of the following syntax:

* `@actionName`
* `@actionName(par1, par2, ...)`

where a parameter can be either a number (`1.0`, `-1234`, `3.14159e3`), a string (`"abcdef"`, `"233333"`) or a boolean (`true` or `false`). Parameters are used by actions for extra information.

Currently implemented layer actions are:

## 3.1 @boxCollider Action

Layer syntax: `@boxCollider([true/false])`

Usage: Manipulates the BoxCollider2D component in the specified child object, to match the position of minimum bounding rect in each frame. 

If a frame doesn't have any pixels, the BoxCollider2D is disabled in that frame by default. You can disable this behaviour by passing an additional `false` argument.

## 3.2 @transform Action

Layer syntax: `@transform()`

Usage: Manipulates the local position of the specified child object, to the average position of all pixels each frame. If a frame doesn't have any pixels, keyframe is not created for that frame.

## 3.3 @event Action

Layer syntax: `@event("messageName" [, param])`

Usage: Create an animation event at the given frames with an optional parameter to send. Only frames that have any pixels actually drawn are included.

## 4 GroupName=>Target

只能在图层组上使用才有效。
当前这个组的名字会被命名为 `<Target>_<GroupName>`,会有一个名字为`<Target>`的图层在第一个这种组的层级中创建，然后所有指向同一名字它的组会被视为是它的子图层组，意味着会生成一个名为`<Target>`的GameObject，同时因为它没有任何的图层，它本身不会产生任何图集。
我设计功能是给一种跨越图层层次但是逻辑上是同一个物件，归纳到一个GameObject方便控制。
比如这个身体，被衣服包围着，它跨越了图层层级，需要与其他动态部件独立。
[[https://github.com/Teemodisi/MetaSpriteEx/raw/master/Images/SpriteSort.gif]]
这只是演示，实际生成是一个纸片人
