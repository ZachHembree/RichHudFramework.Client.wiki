In [part 1](https://github.com/ZachHembree/RichHudFramework.Client/wiki/Example-Mod:-Text-Editor-(Part-1)), we created an interactable windowed textbox. In this part, we're going to build on that by adding adding a keybind to toggle the window and by adding scrollbars to our text box.

#### Namespaces Used:
```csharp
using RichHudFramework.Client;
using RichHudFramework.UI;
using RichHudFramework.UI.Client;
using RichHudFramework.UI.Rendering;
using Sandbox.ModAPI;
using System;
using VRage.Game;
using VRage.Game.Components;
using VRage.Input;
using VRageMath;
```

 1. #### Toggle bind:
	Before we can start adding key binds, we're going to need to register a bind group. Binds within the same group cannot use the same keys or have the same name, and for that reason, the methods for registering binds wont actually allow you to register binds that conflict with any that are already registered.

	It is technically possible to create more than one bind with the same key combination by using the TrySetCombo() method in IBind, but only one bind with that combo will actually work.
	```csharp
	public sealed class ExampleModMain : MySessionComponentBase
	{
	    private TextEditor editorWindow;
	    private IBindGroup editorBinds;
	    private IBind editorToggle;

	    ...

	    private void HudInit()
	    {
	        ...
			
		// Exactly what it says on the tin: retrieves the bind group with the given
		// name or creates a new one. In this case, it's creating one.
		editorBinds = BindManager.GetOrCreateGroup("editorBinds");

		// ControlData is an intermediate type used to streamline bind registration by 
		// allowing you to mix MyKeys and RichHudControls enums in the same collection.
		editorToggle = editorBinds.AddBind("editorToggle", new ControlData[] { MyKeys.F1 });

		editorToggle.OnNewPress += ToggleEditor;
	    }
	    ...
	```
	Now that's out of the way, we can define the ToggleEditor() method that the bind will be invoking:
	```csharp
	    ...
	    // Framework binds are only updated if the client is currently registered, so there's
	    // no need to add a registration check here.
	    private void ToggleEditor()
	    {
	        if (MyAPIGateway.Gui.ChatEntryVisible)
	        {
		    editorWindow.Visible = !editorWindow.Visible;
	        }
	    }
	    ...
	}
	```
	F1 is already bound to the in-game help menu, but we can get around that by requiring chat to be open first, and since the cursor is only available while chat is open, it actually works out pretty nicely.
 2. #### Add Scrollbars and Update Member Styling:
	
	Last time, we didn't have to worry about manually sizing or positioning our UI elements, but this time we need to make room for the scrollbars by aligning the textbox to the top left corner and making it just a little bit smaller. To do that, we're going to be using the ParentAlignment property to reposition the text box, and in the next part we'll be manually resizing the textbox by overriding the Layout() method instead of using DimAlignment.
	```csharp
	private class ScrollableTextBox : HudElementBase
	{
	    public readonly TextBox text;
	    private readonly ScrollBar horizontalScroll, verticalScroll;

	    public ScrollableTextBox(IHudParent parent = null) : base(parent)
	    {
	        text = new TextBox(this)
	        {
		    // Align the text box to the upper left corner of the parent element and 
		    // keep it on the interior while taking any changes to padding into account.
		    ParentAlignment = ParentAlignments.Top | ParentAlignments.Left | ParentAlignments.Inner | ParentAlignments.UsePadding,
		    // Same as last time:
		    BuilderMode = TextBuilderModes.Wrapped,
		    Format = GlyphFormat.White,
		    VertCenterText = false,
		    AutoResize = false,
		};
		...
	```
	Now that's out of the way, we can start adding in the scrollbars. Let's start with the one on the bottom. We're parenting this directly to ScrollableTextBox, just like the text box, but this time we're aligning it to the bottom, and since the text box is the only element here that needs to be manually resized, we can use DimAlignment again.
	```csharp
		...
		// This will control our horizontal text offset (left/right).
		horizontalScroll = new ScrollBar(this)
		{
		    // This will make it oriented horizontally
		    Vertical = false,
		    // This will align it to the bottom interior edge of the ScrollableTextBox .
		    ParentAlignment = ParentAlignments.Bottom | ParentAlignments.InnerV | ParentAlignments.UsePadding,
		    // Match the width of the whole element less padding
		    DimAlignment = DimAlignments.Width | DimAlignments.IgnorePadding,
		    Padding = new Vector2(8f),
		    Height = 18f,
		};
		...
	```
	Last time, we used the DimAlignments.Both flag, but this time, we only need to match the width of the element, since the height of the scrollbar is fixed.

	For the vertical scrollbar, instead of parenting this to the ScrollableTextBox, like the last two elements, we're going to be parenting it to the text box instead. By doing that, we'll be able to use DimAlignment to set its height since the textbox height will already be at the correct value, or at least it will be when we write the code for updating it in the next section.
	```csharp
		...
		// This will control our vertical text offset (up/down).
		verticalScroll = new ScrollBar(text)
		{
		    // When set to true, the scrollbar will be oriented vertically s.t.
		    // it slides up/down as opposed to left/right.
		    Vertical = true,
		    // This will align the scrollbar to the right exterior edge of the 
		    // text box
		    ParentAlignment = ParentAlignments.Right,
		    // Match to the height of the text box
		    DimAlignment = DimAlignments.Height,
		    Padding = new Vector2(8f),
		    Width = 18f,
		};
	    }
	}
	```
	You may be wondering why I haven't changed the coloring for either of the scrollbars, and that would be because I happen to know that these elements were repurposed from the Rich HUD Terminal. That and it says "Designed to mimic the appearance of the scrollbars used in SE" in the class description, meaning that they've already been styled to fit in with the rest of the game's UI elements.
	
 3. #### Manually Resize Text Box and Scrollbars:
	Now it's time for the fun part; now we get to play wtih Layout(). Every type of HudElementBase has a Layout() method and a Draw() method. Both of these methods are called by MySessionComponentBase.Draw(), but Layout() is called first and and will be updated periodically for elements not being drawn, whereas Draw() is called after layout and is only called when the element and its parent elements have their Visible property set to true. If any parent element higher up in the heirarchy has Visible set to false, none of its child elements will draw.

	You should almost never use Draw(); that method should only be used if you're actually drawing a billboard manually. For everything else, whether you're updating the size or position of an element, use Layout().

	Now that's out of the way, lets get back to work. We're essentially doing what DimAlignment would've done internally, but with one exception: we need to subtract the width/height of the vertical/horizontal scrollbars from the textbox:
	```csharp
	protected override void Layout()
	{
	    // Set text box dimensions
	    text.Width = Width - verticalScroll.Width - Padding.X;
	    text.Height = Height - horizontalScroll.Height - Padding.Y;
	    ...
	```
	Nothing crazy, but we've just one more detail to take care of before we move onto handling the input from the scrollbars. While we set the size of the scrollbar elements themselves in the last section, we still need to adjust the size of their sliders. I don't know if you've noticed, but every scrollbar pretty much in every text editor/viewer ever resizes its text sliders in proportion to the amount of text that can fit on the screen/window, and I want ours to do the same.
	
	To accomplish that, we're going to need to need to be able to check the total size of the text in the text box, both inside and outside the bounds of the element, and to do that, we're going to need to access the text box's ITextBoard element. From there it's as simple as calculating the ratio between the text board's Size and and its TextSize and using that to scale the width and height of the horizontal and vertical scrollbar sliders respecitvely:
	```csharp
	    ...
	    // ITextBoard.Size returns the size of the text element as rendered
	    // ITextBoard.TextSize returns the total size of the text both within and outside
	    // the bounds of the element.
	    ITextBoard textBoard = text.TextBoard;

	    // Scale the width of the horizontal slider by the ratio between the width of the text 
	    // box and the total width of the text.
	    horizontalScroll.slide.SliderWidth = (textBoard.Size.X / textBoard.TextSize.X) * horizontalScroll.Width;

	    // Same thing as what we're doing above, just on the Y-axis.
	    verticalScroll.slide.SliderHeight = (textBoard.Size.Y / textBoard.TextSize.Y) * verticalScroll.Height;
	}
	```
	Every text element is backed by an ITextBoard instance. You won't be using most of its features most of the time, but it'll probably be worthwhile to take a look at the ITextBoard and ITextBuilder interfaces.
	
 4. #### Update Text Offset using Slider Positions:
	Now that we've added the physical sliders, we're going to need to add some logic to convert the current value of those sliders into an actual text offset, but only when those sliders are being clicked.
	
	ITextBoard.TextOffset controls the position of the text contained by the text element w/respect to that element's center, and any characters placed outside the element by the offset will be clipped. By default, a text offset of (0,0) will place the upper left hand corner of the text in the upper left hand corner of the text box. Setting a negative/positive X-offset would move the text left.right; setting a negative/positive Y-offset would move the text up/down. 

	Accordingly, if you wanted to move the rightmost portion of the text to the leftmost side of the text box, you'd set an X-offset of -(TextSize.X - Size.X), and in order to avoid moving the text too far left, you'd want to ensure that offset is never greater than 0.
	
	```csharp
	protected override void HandleInput()
	{
	    ITextBoard textBoard = text.TextBoard;
	    IMouseInput horzControl = horizontalScroll.slide.MouseInput,
	        vertControl = verticalScroll.slide.MouseInput;

	    // If the total width of the text is greater than the size of the element, then I can 
	    // scroll horiztonally.
	    horizontalScroll.Max = Math.Max(0f, textBoard.TextSize.X - textBoard.Size.X);

	    // Same principle, but vertical and moving up. TextBoards start at the first line which 
	    // means every line that follows lower than the last, so I need to move up.
	    verticalScroll.Max = Math.Max(0f, textBoard.TextSize.Y - textBoard.Size.Y);

	    // Unless the scrollbars are currently clicked, the offset should determine their 
	    // position. Otherwise, their position should determine the offset.
	    if (!horzControl.IsLeftClicked)
		horizontalScroll.Current = -textBoard.TextOffset.X;

	    if (!vertControl.IsLeftClicked)
		verticalScroll.Current = textBoard.TextOffset.Y;

	    // I decided to set the horizontal offset negative here because I wanted to use the Max
	    // property for both scrollbars.
	    textBoard.TextOffset = new Vector2(-horizontalScroll.Current, verticalScroll.Current);
	}
	```
### Conclusion:
Now that's all done, we should now have scrollbars and a keybind for toggling our editor window. This mod still doesn't really do anything, but that'll improve as we progress.

If you load up the updated mod, you should find that your window now has a couple scrollbars on it, but in order to see whether or not the scrollbars are actually working you'll need to add some text. You could type something in or you could just paste in a couple paragraphs of [Lorem Ipsum](https://www.lipsum.com/feed/html) in the TextEditor constructor:

```csharp
textBox.text.Text = @"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Donec et tincidunt neque, sit amet lacinia felis. Morbi condimentum, felis ut molestie tincidunt, ligula sapien viverra diam, vel rhoncus felis lacus sit amet augue. Sed accumsan massa urna, quis laoreet libero eleifend at. Aliquam vel erat vel quam congue pretium. Mauris quis laoreet magna, consectetur auctor turpis. Pellentesque eleifend convallis elementum. Aliquam ex libero, cursus nec dolor nec, mattis consequat ligula. Cras orci risus, fermentum id mauris interdum, volutpat tempor orci. Vestibulum in euismod est. Nunc vel egestas diam. Nunc fermentum enim eros, et tincidunt odio molestie vitae.

Morbi vel pulvinar est. Morbi nibh lacus, dignissim et venenatis at, auctor eu dui. Donec sit amet aliquam lorem, eget finibus arcu.Ut et quam eu sapien euismod tincidunt.Aliquam quis mauris id enim sodales vulputate et sit amet leo.Quisque placerat, quam ac volutpat vehicula, est turpis porttitor arcu, sit amet mollis risus enim nec diam. Aenean varius, nunc ut pharetra dapibus, sapien augue aliquet lacus, nec efficitur arcu lectus laoreet neque.Nam vehicula, diam sit amet malesuada interdum, magna sapien consequat leo, at imperdiet metus tortor ut nisi. Ut efficitur eleifend fermentum. Praesent a luctus ante. Sed quis erat elit. In faucibus interdum velit at suscipit. Phasellus et sem consequat, suscipit erat in, dapibus velit.";	
```

On startup, you should see something like this:

![enter image description here](https://i.imgur.com/UQpYVBV.jpg)

And if you change the BuilderMode for the text box to Lined instead of Wrapped, it should look like this:

![enter image description here](https://i.imgur.com/EO6elpm.jpg)