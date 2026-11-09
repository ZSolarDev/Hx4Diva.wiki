### Dear ImGui in Hx4Diva

Hx4Diva comes with [`linc_imgui`](https://github.com/Aidan63/linc_imgui), a library for [Dear ImGui](https://github.com/ocornut/imgui) in Haxe. You can also notice that it expands it, with [`imgui.ImGuiDx11`](https://github.com/ZSolarDev/Hx4Diva/blob/main/src/imgui/ImGuiDx11.hx), adding DirectX support as well as support with Hx4Diva, so that you can easily use ImGui in Project DIVA. The way it's specifically tailored towards Hx4Diva is that it recreates itself every time the swap chain changes via the [OnSwapChain](https://github.com/ZSolarDev/Hx4Diva/wiki/Hooking#onswapchaindxgiswapchain---void) hook. It's simple to use:
```haxe
Diva.hookManager.registerModHook(D3DInit((swapChain, device, deviceCtx) -> {
    ImGuiDx11.init(swapChain, device, deviceCtx);
}));
Diva.hookManager.registerModHook(OnFrame((swapChain) -> {
    ImGuiDx11.begin();
    // Draw ImGui from ImGui.__ here
    ImGuiDx11.end();
}));
```
To destroy ImGui, you can run `ImGuiDx11.destroy()`. The `revive` parameter is whether it should unregister the OnSwapChain hook. This is set to `true` while recreating itself in its OnSwapChain hook, but in most cases, you'd want to leave it blank so it can default to `false`, or pass in `false`.