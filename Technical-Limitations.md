Technical Limitations are listed item by item below.

### Describe Type

[Rtti](https://haxe.org/manual/cr-rtti.html) is used because [OpenFL](https://lib.haxe.org/p/openfl/) does not support [describeType](https://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/utils/package.html#describeType()).<br>
It is highly recommended not to be included in the production version as it contains a lot of data about the [rtti](https://haxe.org/manual/cr-rtti.html) 
 source code.<br>
Also, [Rtti](https://haxe.org/manual/cr-rtti.html) can't be said to be fully integrated, so it's actually not very stable.

### Styling (OpenFL 9.0.2 or lower)

Since there is no StyleSheet support on version 9.0.2 and under, the style is applied with a different method.<br>
For this reason, some styling features may not work.