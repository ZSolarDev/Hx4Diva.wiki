This page contains small, single-file example mods to reference.

## Simple Text Rendering

`Spr` exposes a function called `drawSimpleText`, which allows you to draw any text you want at any color and resolution at any position with a set font and clip. Below is a simple demo of how to use it to render the current song in the PV select menu.

```haxe
package;

import diva.Diva;
import diva.types.display.spr.Spr;
import diva.types.pv_db.PvDB;

class Main {
    // Stores the name of the currently selected PV.
    static var curPvName:String = '';

    // Mod DLL entrypoint.
    public static function main() {
        Diva.initMod(); // Initialize the mod.
        
        // Make a hook that runs code when the PV select menu updates.
        Diva.hookManager.registerMenuHook(OnMenuUpdate((ctx) -> {
            // Use the exposed PV ID of the currently selected PV, and use it to
            // find its PV entry in the database to retrieve its name as a string.
            curPvName = PvDB.findPVEntry(ctx.selection.pvId)[0].songName.toString();
        }));

        // Make a hook that runs code when the PV select menu is being drawn.
        Diva.hookManager.registerMenuHook(OnMenuDraw(() -> {
            // Draw simple text with parameters:
            // x: center(cause center param is true), y: 100, res: 2(smaller res = bigger text), 
            // prio: 20, text: (text below), center: true(centers on x axis), color: white, and no clip.
            Spr.drawSimpleText(0, 100, 2, 20, 'Current song: $curPvName', true, 0xFFFFFFFF, null);
        }));
    }
}
```

***This demo produces the following result.***

<img width="1917" alt="image" src="https://github.com/user-attachments/assets/7c2c55b5-448c-4f60-9451-58e633056caa" />

***As you can see, there is our "Current song:" text, centered at the top of the screen.***

# AETs

## Adding Custom AETs

TODO

## Modifying Existing AETs in Gameplay

In addition to creating your own AET elements, you can also modify already existing ones. Each target in the game actually exposes its target AET, the button's AET, and the AET of the target effect. In this demo, I'll be modifying the target's AET.

```haxe
package;

import cpp.RawPointer;
import diva.Diva;
import diva.types.Vec3;
import diva.types.display.aet.Aet;

class Main {
    // Mod DLL entrypoint.
    public static function main() {
        Diva.initMod(); // Initialize the mod.

        // Register a hook to run code when each target's kiseki is being drawn.
        // Technically it's specifically for drawing it's kiseki, but we really
        // just need a hook that runs for every target alive, and this will satisfy
        // that condition.
        Diva.hookManager.registerGameHook(OnDrawKiseki((ctx) -> {
            // Put the target's AET into a variable so we can use it
            // without having to get it from the context every time. (clean)
            var targetAet = ctx.target.targetAet;

            // Stop the target's AET, and make its "clock hand" go to 360 degrees.
            Aet.setPlay(targetAet, false);
            Aet.setFrame(targetAet, 360);

            // Create a new scale for the target's AET, and set it.
            var scale = new Vec3(1.5, 1.5, 1.5);
            // We need to use addressOf() to get a pointer to the scale variable,
            // as that's what the function expects.
            Aet.setScale(targetAet, RawPointer.addressOf(scale));
        }));
    }
}
```

***This demo produces the following result.***

<img width="1917" alt="image" src="https://github.com/user-attachments/assets/7ed2a8da-7882-43c7-a380-3009c07e03aa" />

***As you can see, each target has its "clock hand" pointed straight up at 360 degrees, and their scale is larger.***