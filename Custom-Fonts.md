Adding custom fonts to the framework is pretty trivial. Just generate the necessary resource files using the font generator, include them with your mod, and register them through the API on HudInit from your main class. But please, try not to violate any copyrights, and make sure you follow the terms of the license for the font you're using.

**Instructions:**
1. Generate the needed resources using the [generation tool](https://github.com/ZachHembree/RichHudFontGen). 
2. Copy everything over from the root of the newly generated font folder to your mod's root. If you didn't set a mod name, you'll need to rename the folder at {FontName}\Data\Scripts\ModName to match the corresponding folder in your mod.
3. Once everything's copied over, make sure you've included the FontData folder in your project and add usings for `RichHudFramework.UI.Rendering.Client` and `RichHudFramework.UI.FontData`.
4. Register the new fonts in your [main class](https://github.com/ZachHembree/RichHudFramework.Client/wiki/Installation-and-Mod-Integration) on HudInit:

```csharp
using RichHudFramework.Client;
using RichHudFramework.UI.Rendering.Client;
using RichHudFramework.UI.FontData;
using VRage.Game;
using VRage.Game.Components;

[MySessionComponentDescriptor(MyUpdateOrder.NoUpdate)]
public sealed class MainModClass : MySessionComponentBase
{
    private static bool fontsRegistered;

...
    private void HudInit()
    {
        // If RHM or this client crashes and reloads, you could end up attempting
        // to register the same font twice. The Font Manager won't allow that, but
        // it's pretty wasteful.
        if (!fontsRegistered)
        {
            FontManager.TryAddFont({FontName}.GetFontData());
            fontsRegistered = true;
        }
    }
...
}
```