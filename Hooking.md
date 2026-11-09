Hooking is the mechanism behind how you interact with the game at runtime. A developer is able to hook into different functions ran by the game, which are exposed by haxe.

Some of these hooks will give you `___Context` objects. Properties will be in there. If there is anything that is a `Pointer`, you can simply do `ctx.___.ref` to access its fields.

# Examples

TODO

# Available Hooks

## Mod "hooks"

The reason I put hooks in quotations was because the calls that will be listed aren't truly hooking into the game, they're simply called for us by Diva Mod Loader.

You can register/unregister these hooks via:

```haxe
Diva.hookManager.registerModHook(hook);
Diva.hookManager.unregisterModHook(hook)
```

### `PreInit(Void -> Void)`

This hook is run before the game's global variables are initialized. You may not need to use this one often.

### `Init(Void -> Void)`

This hook is run after the game's global variables are initialized. Run most of your mod initialization here.

### `PostInit(Void -> Void)`

This hook is run after all mod DLL's are fully loaded.

### `D3DInit((DxgiSwapChain, D3d11Device, D3d11DeviceContext) -> Void)`

This hook is run when the game's Direct3D is initialized. You can use this in combination with the `OnFrame()` mod hook and `ImGuiDx11` to render ImGui. Look at the [ImGui page of the wiki.](https://github.com/ZSolarDev/Hx4Diva/wiki/Dear-ImGui)

### `OnFrame(DxgiSwapChain -> Void)`

This hook is run every frame before the current frame is presented to the screen.

### `OnResize(DxgiSwapChain -> Void)`

This hook is run every time the games buffers are resized, primarily during window resizing.

### `OnSwapChain(DxgiSwapChain -> Void)`

This hook is run when the swap chain is changed.

## Gameplay hooks

These are hooks that run while someone is playing a song/PV, with the one exception being `OnPvDBParseEntry`(see below.)

You can register/unregister these hooks via:

```haxe
Diva.hookManager.registerGameHook(hook);
Diva.hookManager.unregisterGameHook(hook)
```

### `

## PV Select Menu Hooks

LIST HERE.