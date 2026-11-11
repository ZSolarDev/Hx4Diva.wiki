This page contains small, single-file example mods to reference.

## *Simple* Text Rendering

`Spr` exposes a function called `drawSimpleText`, which allows you to draw any text you want at any color and resolution at any position with a set font and clip. Below is a simple example of how to use it to render the current song in the PV select menu.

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
            // x: center(cause center param is true), y: 100, res: 15, prio: 20, text: (text below),
            // center: true(centers on x axis), color: white, and no clip.
            Spr.drawSimpleText(0, 100, 15, 20, 'Current song: $curPvName', true, 0xFFFFFFFF, null);
        }));
    }
}
```