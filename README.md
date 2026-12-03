# Geekbench 7 for Flatpak

Geekbench 7 is a cross-platform system benchmark tool. On Linux is command-line only.

> [!NOTE]
>
> This repository packages the ARM64 **preview** build available on their servers. Use at your own risk.

## Building

```
flatpak-builder build-dir --user --ccache --force-clean --install com.geekbench.Geekbench7.yml
```

Then you can run it via the command line:

```
flatpak run com.geekbench.Geekbench7
```

And with arguments too:

```
flatpak run com.geekbench.Geekbench7 --compute vulkan
```
