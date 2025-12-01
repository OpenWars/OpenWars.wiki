You can download OpenWars' source code from either our [Releases](https://github.com/OpenWars/OpenWars/releases) (click on `Source`) or from Git.

> [!IMPORTANT]
> This is no longer up to date. We're making big changes on this so until we've reached a stable point this won't get updated. But reading the latest CMakeLists.txt may be easier than to wait for it.

## Linux/Mac
OpenWars has several dependencies.
* [`raylib`](https://github.com/raysan5/raylib)
* lua
* [`sol2`](https://github.com/ThePhD/sol2)
* [`clay`](https://github.com/nicbarker/clay)

In the case of Sol2 and Clay, they're included as a sub-module in git.

```sh
git submodule init
git submodule update
```

Follow their respective instructions on building and installing.

For convenience, you can use CMake:
```sh
mkdir out
cd out
cmake ..
```
`make` is also available.

## Windows
We're not actively supporting other platforms (yet). But technically, you could build OpenWars on Windows with the appropiate setup.