<!--{{% adjust-paths %}}-->
<table id='top' width='100%' border='0'>
    <tr>
        <td align='center' valign='middle' width='96'>
            <picture>
                <source media='(prefers-color-scheme: dark)' srcset='assets/icon_dark.png'>
                <source media='(prefers-color-scheme: light)' srcset='assets/icon_light.png'>
                <img src='assets/icon.png' width='48' alt='Icon' title='Shapes: Persistent shape palette plus helpers for better Moho&reg; vector/s management.' class='colorize'>
            </picture>
        </td>
        <td align='right' valign='middle' width='916' nowrap>
            <a href='https://github.com/lost-scripts/ls_shapes/releases/latest/download/ls_shapes.zip' title='Download latest version...'><img src='https://img.shields.io/github/downloads/lost-scripts/ls_shapes/total?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA1MTIgNTEyIj48cGF0aCBmaWxsPSIjZWVlIiBkPSJNMjg4IDMyaC02NHYyMTRsLTc3LTc4LTQ1IDQ1IDE1NCAxNTUgMTU0LTE1NS00NS00NS03NyA3OHpNNjQgMzUyYTY0IDY0IDAgMCAwLTY0IDY0djMyYTY0IDY0IDAgMCAwIDY0IDY0aDM4NGE2NCA2NCAwIDAgMCA2NC02NHYtMzJhNjQgNjQgMCAwIDAtNjQtNjRIMzQ3bC00NiA0NWE2NCA2NCAwIDAgMS05MCAwbC00NS00NXptMzY4IDU2YTI0IDI0IDAgMSAxIDAgNDggMjQgMjQgMCAxIDEgMC00OHoiLz48L3N2Zz4=&color=blue&label=Download' alt='Download'></a> 
            <a href='https://github.com/lost-scripts/ls_shapes/releases/latest' title='Go to release in GitHub...'><img src='https://img.shields.io/github/v/release/lost-scripts/ls_shapes?logo=github&color=yellow&label=Release' alt='Release'></a> 
            <a href='https://moho.lostmarble.com/' title='Go to Moho® homepage...'><img src='https://img.shields.io/badge/For-Moho_Moho®_14.5+_Pro-orange' alt='Moho'></a> 
        </td>
    </tr>
</table>
<!--{{% /adjust-paths %}}-->
 
# LS Shapes Window

Persistent shape palette plus helpers for better handling of Moho® vectors in general and *Liquid Shapes* in particular. This script offers a visual and user-friendly interface to perform everything from basic to complex shape operations, along with dedicated window modes that also take style and point group management to the next level!

<br>

## Gallery

<details align="center" width="100%" class="gallery-holder" style="cursor: pointer; user-select: none;">
<summary title="Click here to expand/collapse image gallery"><strong>UI</strong> <sub><sup>(Expand/Collapse)</sup></sub><br><br>

[![UI](assets/image_gallery.png "UI")](#! "UI")
</summary><br>

<table align="center" border="0" class="gallery"><tr>
<td width="178" valign="top"><!-- width="1024px" for full width container-->

![SHAPE Mode](assets/image_gallery_mode_1.png "SHAPE Mode for shape management")
</td><td width="178" valign="top">

![STYLE Mode](assets/image_gallery_mode_2.png "STYLE Mode for style management")
</td><td width="178" valign="top">

![STYLE Mode](assets/image_gallery_mode_3.png "GROUP Mode for point group management")
</td><td width="178" valign="top">

![TWEAK Menu](assets/image_gallery_tweak_menu.png "TWEAK Menu for shape tweaking & utils")
</td><td width="264" valign="top">

![LIVE Swatches](assets/image_gallery_view_swatches.gif "Live/Scrollable (plus customizable) Swatches")
</td><td width="178" valign="top">

![COMPACT Mode](assets/image_gallery_window_compact.png "Or just keep it compact...")
</td>
</tr></table>
</details>
<!--
<details align="center" width="100%" class="gallery-holder" style="cursor:pointer; user-select: none;">
	<summary title="Click the arrow to expand/collapse image gallery">
		<a inert href="#!"><img align="center" height="96px" src="assets/image_gallery.png" onerror="this.onerror=null; this.src=this.getAttribute('src').split('/').pop();" alt="Script UI" style="vertical-align: middle;"></a>&ensp;&ensp;
	</summary>
	<br>
	<table align="center" border="0" class="gallery">
		<tr>
			<td nowrap data-comment="Use width='1024px' for full width container">
				<img src="assets/image_gallery_1.png" onerror="this.onerror=null; this.src=this.getAttribute('src').split('/').pop();" title="SHAPE Mode for shape management" height="512px" align="top">&ensp;
				<img src="assets/image_gallery_2.png" onerror="this.onerror=null; this.src=this.getAttribute('src').split('/').pop();" title="STYLE Mode for style management" height="512px" align="top">&ensp;
				<img src="assets/image_gallery_3.png" onerror="this.onerror=null; this.src=this.getAttribute('src').split('/').pop();" title="GROUP Mode for point group management" height="512px" align="top">&ensp;
				<img src="assets/image_gallery_4.png" onerror="this.onerror=null; this.src=this.getAttribute('src').split('/').pop();" title="TWEAK Menu for shape tweaking &amp; utils" height="512px" align="top">&ensp;
				<img src="assets/image_gallery_5.gif" onerror="this.onerror=null; this.src=this.getAttribute('src').split('/').pop();" title="Live/Scrollable (plus customizable) Swatches" height="512px" align="top">&ensp;
				<img src="assets/image_gallery_6.png" onerror="this.onerror=null; this.src=this.getAttribute('src').split('/').pop();" title="Or just keep it compact..." align="top">
				<br>
			</td>
		</tr>
	</table>
</details>
-->
<br>

## Features

- Visualize layer contents and shape relationships at a glance.
- Make the most of *Liquid Shapes* thanks to improved management.
- Rename, reorder, hide/show, etc. one or more elements with ease.
- New ways of shape creation (including *stacked shapes*) no matter the current tool.
- Shape selection helpers: Select all, Inverse, Similar, Identical...
- Enhanced, optional, and mode-sensitive *Point-Based Selection*.
- Improved *Style* handling, picking and creation.
- Improved *Point Group* management, reordering and modification.
- Many interactive "live" Swatches (and you can easily make your own!).
- HSV color model, including *Auto-Ink* and recoloring features, plus many other helpful utilities.
- Merge several vector layers into only one (even preserving some non-copyable properties).
- Several window display modes and adaptability to better suit your needs.
- And... much more!

<br>

## Download & Install

[**Download**][h-shield1-a] the file, **unzip** it, and proceed with the installation method of your choice...

| MANUAL (RECOMMENDED)                                                             | ASSISTED BY MOHO®                                                                |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| 1. You'll get some of these folders:  `Menu / ScriptResources / Tool / Utility`  | 1. In Moho®, go to "Scripts > Install Script…" to open the installation wizard*  |
| 2. Place'em all into the *Scripts* folder of your [Custom Content Folder][3-1a]  | 2. Click *Select A Script Folder*, browse to the unzipped folder & **select it** |
| 3. Restart Moho or press `Alt + Shift + Ctrl + L` to *Reload Tools And Brushes*  | *  More details in chapter [23.17 Install Script…][3-2a] of Moho® user's manual  |

And that's all! The script should appear in *Tools* palette and/or under *Scripts* menu.

> ⚠ **WARNING:** Please, make sure you have uninstalled every Lost Script on your system before removing any shared resource or they may start throwing errors or stop working. For uninstalling a script, just remove any file and folder matching its name and restart Moho® or Reload Tools And Brushes if necessary.

<br>

## Usage

1. **Opening**: Open *Shapes Window* from Moho's *Tools* palette or via its menu entry in *Scripts >- Lost Scripts* (or assign a shortcut, e.g. `Shift+S`, for quicker access).
2. **Operating**: You can now keep it permanently open to visualize and perform various operations related to Moho® vectors.
3. **Customizing**: Unfold the window's *Main Menu* (≡ at top left) to access different settings & actions.
4. **Tooltips**: If *Beginners Mode* is checked, holding the cursor over the different elements will give a hint of their functionality.
5. **Quick Help**: There is also a handy dialog with plenty of valuable info, accessible via *Main Menu > Help...*

<br>

![HELP Image](assets/HELP.png "Quick Help Image")

<br>

## Collab & Support

Suggestions and bugs can be reported in the [<i>Issues</i>](https://github.com/lost-scripts/ls_shapes/issues "Go to the ''Issues'' section") section (preferably) or in the corresponding topic, if any, in [<i>Scripting</i>](https://www.lostmarble.com/forum/viewforum.php?f=12 "Go to the Lost Marble Forum ''Scripting'' section") section of the [<i>Lost Marble Forum</i>](https://www.lostmarble.com/forum "Go to the ''Lost Marble Forum''").

<br>

## Acknowledgments

My sincere thanks to...

- **Stanislav Zuliy** (Stan), for all his contributions & generosity.
- **Lukas Krepel**, for paving the *modeless* way 🙂
- **Mike Kelley**, for allowing me use the guts of his great *Adjust Colors* script.
- **Wes** (synthsin75), **Paul** (hayasidist) & **Sam** (SimplSam), for their support at the [LM forums](https://www.lostmarble.com/forum).
- **Copilot** & **ChatGPT**, for... erm... Why not? 🤷‍♂️

And, of course, to **Lost Marble** and the talented Moho® team for all the hard work and for making this all possible (again).

<br>

## Other...

- <a href="https://lost-scripts.github.io/scripts/ls_shapes" data-alt-href="https://github.com/lost-scripts/ls_shapes" data-alt-textContent="Shapes window repository" data-alt-title="Go to the Shapes Window repository...">Shapes Window webpage</a>
- [Lost Marble Forum topic](https://www.lostmarble.com/forum/viewtopic.php?t=36508 "Go to the Lost Marble Forum topic...")

---

[h-shield1-i]: https://img.shields.io/github/downloads/lost-scripts/ls_shapes/total?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA1MTIgNTEyIj48cGF0aCBmaWxsPSIjZWVlIiBkPSJNMjg4IDMyYTMyIDMyIDAgMSAwLTY0IDB2MjQzbC03My03NGEzMiAzMiAwIDAgMC00NiA0NmwxMjggMTI4YzEzIDEyIDMzIDEyIDQ2IDBsMTI4LTEyOGEzMiAzMiAwIDAgMC00Ni00NmwtNzMgNzRWMzJ6TTY0IDM1MmMtMzUgMC02NCAyOS02NCA2NHYzMmMwIDM1IDI5IDY0IDY0IDY0aDM4NGMzNSAwIDY0LTI5IDY0LTY0di0zMmMwLTM1LTI5LTY0LTY0LTY0SDM0N2wtNDYgNDVhNjQgNjQgMCAwIDEtOTAgMGwtNDUtNDVINjR6bTM2OCA1NmEyNCAyNCAwIDEgMSAwIDQ4IDI0IDI0IDAgMSAxIDAtNDh6Ii8+PC9zdmc+&color=blue
[h-shield1-a]: https://github.com/lost-scripts/ls_shapes/releases/latest/download/ls_shapes.zip "Download latest version..."

[h-shield2-i]: https://img.shields.io/github/release/lost-scripts/ls_shapes?logo=github
[h-shield2-a]: https://github.com/lost-scripts/ls_shapes/releases/latest "Go to the release in GitHub..."

[h-shield3-i]: https://img.shields.io/badge/for-Moho_Pro_14.5+_(Win)-orange
[h-shield3-a]: https://moho.lostmarble.com/ "Go to the Moho® website..."

[3-1a]: https://manual.lostmarble.com/app/page/1bmBks7y8KPdbPd-ll9kQGPdZJfDf3Rq67BCp8F5Y-FI?p=1UxA8Gi5DttJku9AmFlSpO0gJw4U9flX3
[3-2a]: https://manual.lostmarble.com/app/page/1IOuEOfMa7kUwqYPi2ABDhwoWE_KXB1OBCC5ib__iyIE?p=1UxA8Gi5DttJku9AmFlSpO0gJw4U9flX3
