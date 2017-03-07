From [kirikiriz file format](https://krkrz.github.io/docs/specification/fileformat.html) page

- Original support font in System fonts folder.
- The prerendered font use [krkrfont](https://krkrz.github.io/docs/specification/fileformat.html) export `.ttf` or `.otf` to kirikiri only `.tft` format font file. Then use `Layer.font.mapPrerenderedFont("FILENAME")` to use.
- Use `addFont.dll` plugin to load `.ttf` `.otf` format font. Detail and usage see [svn readme](https://sv.kikyou.info/svn/kirikiri2/trunk/kirikiri2/src/plugins/win32/addFont/readme.txt) page.

The example to use addFont plugin in tjs. (KAG system)

```javascript

// In Initialize.tjs Plugins.link place, put addFont.dll to plugins/ folder
Plugins.link("addFont.dll");

// put font file under data/
System.addFont("SourceHanSansCN-Normal.otf", true);

var layer = new Layer(kag, kag.fore.base);

with (layer) {
	.loadImages("test.png");
	.setPos(0, 0);
	.setSizeToImageSize();
	.font.face = "思源黑体 CN Normal";
	.font.height = "24";
	.drawText(0, 0, "中文显示测试", 0x000000);
	.visible = true;
}

```
