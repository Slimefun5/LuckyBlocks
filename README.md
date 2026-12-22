# LuckyBlocks

[![Build Status](https://Slimefun5.github.io/builds/Slimefun5/LuckyBlocks/stable/badge.svg)](https://Slimefun5.github.io/builds/Slimefun5/LuckyBlocks/stable)
![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/Slimefun5/LuckyBlocks/total)
[![GitHub Followers](https://img.shields.io/github/followers/Slimefun5?style=social)](https://github.com/Slimefun5)
[![GitHub Stars](https://img.shields.io/github/stars/Slimefun5/LuckyBlocks?style=social)](https://github.com/Slimefun5/LuckyBlocks)

A Slimefun addon that adds Lucky Blocks with randomized rewards and events.

## Requirements
- Java 25
- Paper 1.16.* - 26.1.*
- Slimefun 5

SlimefunLuckyBlocks adds Lucky Blocks to your server with randomized rewards and events.

## :floppy_disk: Installation

| LuckyBlocks | Slimefun5 | Minecraft |
|-------------|-----------|-----------|
| UNOFFICIAL  | 5.3.3.1+    | 1.21.x    |

Place the JAR in your `plugins/` folder. Slimefun5 must be installed first.

## :beetle: Bug Reports

Report bugs at [GitHub Issues](https://github.com/Slimefun5/LuckyBlocks/issues).

## :open_book: Contributing

Please follow the [Slimefun5 Contributing Guidelines](https://github.com/Slimefun5/Slimefun5/blob/master/CONTRIBUTING.md).

## Developer API

You can easily depend on this project using [github-gradle](https://github.com/intisy/github-gradle).

In your `build.gradle.kts`:

```kotlin
plugins {
    id("io.github.intisy.github-gradle") version "1.8.2.1"
}

dependencies {
    "githubCompileOnly"("Slimefun5:LuckyBlocks:v1.0.1")
}
```
