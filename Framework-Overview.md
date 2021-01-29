To make effective use of this framework, you'll need to have a fairly decent idea of how it all fits together. The following is an overview of its most important components.

### Text Rendering:  
The text renderer allows you to specify font style, alignment, color, and text size per-character. Well, technically for every string, but nothing is stopping you from making 1-character strings. Aside from common sense, of course.

* [RichText](https://github.com/ZachHembree/RichHudFramework.Client/blob/master/Shared/UI/HUD/RichText/RichText.cs): This type is primarily used to set/retrieve text from UI elements. It's essentially a reusable collection of StringBuilders, each with a corresponding [GlyphFormat](https://github.com/ZachHembree/RichHudFramework.Client/blob/master/Shared/UI/HUD/RichText/GlyphFormat.cs) field. If you're looking to create large sections of text with complicated formatting, then this is probably a good place to start. 
	* Strings and StringBuilders are **implicitly castable** to this type. Any time unformatted text is assigned to a RichText field, a new RichText object will be instantiated. This is fine for initializing text fields in constructors, but if you're updating text in a loop, you're going to want to manage this a little more carefully.
	* Line alignment is determined by the first character in the line.
	* Supports collection initializer syntax:

	    ```csharp
        GlyphFormat formattingA = new GlyphFormat(), formattingB = new GlyphFormat();
        var text = new RichText()
        {
            {"Text using formattingA", formattingA}, {formattingB, "Text using formattingB\n"},
            {"More text using formattingA", formattingA}
        };
	    ```

	But most of the time, you'll likely just be adding/updating a single line of text without changing the formatting. In that case, you can just set the default formatting for the element once and just pass in a regular, unformatted string.
	```csharp
	textElement.Format = new GlyphFormat(size: 2f, color: Color.Red);
	textElement.Text = "Big Red Warning Text";
	```
 
* [ITextBuilder](https://github.com/ZachHembree/RichHudFramework.Client/blob/master/Shared/UI/HUD/Rendering/TextBuilderInterfaces/ITextBuilder.cs): It's essentially a jagged, two-dimensional StringBuilder, but with fewer helper methods. Lines run along the X-axis, characters run along the Y-axis. Every text element in the framework is backed by one of these. Even when you're using an element's RichText property, you're using TextBuilder.

    If you're planning on updating text in a loop, then you'll want to use this, either by directly appending to it or by setting its text with your own reusable StringBuilders and RichText objects.

  * **BuilderModes:**
    * Unlined: No line breaks allowed, no text wrapping. If you add a line break, it'll just filter it out of the string.
    * Lined: Lines separated by **'\n'**
    * Wrapped: Lines separated by **'\n'** and wrap to the next line once the line width exceeds the width of the text element.
   * By default, all text elements have their builder set to **unlined**. If you want to use multiple lines or if you want text wrapping, you'll need to change the builder mode.
  * [ILine](https://github.com/ZachHembree/RichHudFramework.Client/blob/master/Shared/UI/HUD/Rendering/TextBuilderInterfaces/ILine.cs): Contains both the list of formatted characters as well as the size of the line.
    * [IRichChar](https://github.com/ZachHembree/RichHudFramework.Client/blob/master/Shared/UI/HUD/Rendering/TextBuilderInterfaces/IRichChar.cs): Contains the size, position, format and associated character.
	    * **Note:** Characters on lines outside the visible range will not have their position updated.
	
* [ITextBoard](https://github.com/ZachHembree/RichHudFramework.Client/blob/master/Shared/UI/HUD/Rendering/TextBuilderInterfaces/ITextBoard.cs): Extends TextBuilder. Every text element uses this type. By default, TextBoards will resize to fit their contents, but they can be configured to be manually resizable; any text that doesn't fit just won't render.

### Font Management:
This framework allows for the addition of custom fonts. You can find the font generator and instructions for it [here](https://github.com/ZachHembree/RichHudFramework.Client/wiki/Custom-Fonts). Custom fonts are shared by every mod using the framework. If you were so inclined, you could create a mod that was nothing more than a font pack for other mods to use.

**Default fonts:**
* Space Engineers default ("white")
* Monospace
* AbhayaLibreMedium (a free Times New Roman alternative)
* BitstreamVeraSans (a free sans serif font)
### HUD Elements:
There are two primary types used in creating the data structure used to organize and update UI elements: IHudParent and IHudNode. IHudParent is the simplest type capable of having child elements, but cannot be parented itself whereas IHudNode, an extension of IHudParent, can be parented. Most of the time, you won't be implementing these interfaces; you'll be basing your elements on HudElementBase, an extension of HudNodeBase (an implementation of IHudNode).

Elements occurring earlier in the hierarchy will be drawn earlier (toward the bottom) and elements that occur later will be drawn after them (toward the top). Child elements are drawn immediately after their parents, and as such, will draw on top of their parents, but not on top of elements occurring higher up and later in the hierarchy. 

Input is updated in a similar manner, but with one exception: child input is updated immediately before that of their parent's. At first glance, reversing the order might seem a little odd, but in actuality it allows you to layer input in a way that is consistent with the way your UI will be drawn; you can build up input layers in the same way you'd layer visual elements.

For a hud element to be drawn and updated, it must be registered to a parent element and have Visible set to true for both itself and its parent. You can draw elements manually or create your own root element, but you won't be doing that very often (if ever). Every client registered with the API will use HudMain.Root as their root element. UI elements have no default parent; if you want to register an element to HudMain.Root you need to do it manually.
### Bind Management:
The Bind Manager allows you to create custom keybinds using the MyKeys and RichHudControls enums or using the names associated with those enums. Each bind belongs to a group; binds within the same group cannot conflict with one another but binds between groups can. Key bind states can be polled using HandleInput() or by subscribing to the desired event.

There is no built-in support for saving bind groups to a config file, but you can retrieve a serializable BindDefinition[] for a group, save that and later reapply it using the RegisterBinds() method.
### Settings Menu:
A resizable and draggable windowed control panel used for configuring client mods. It's a bit like the Text HUD API's Mod Menu, but with a facelift and a bunch of new controls. Every mod gets its own root tab (disabled by default). With the hierarchy looking something like:

* Mod Root:
  * Pages:
    * ControlPages: Essentially just a vertically scrolling list of control categories.
      * Categories: A horizontally scrolling list of controls organized into tiles.
	      * Tiles:
	        * Controls
    * BindPages: Specialized control pages that can only contain bind group controls.
      * BindGroups
    * TextPages: Not implemented yet. These will essentially just be a scrollable text box.