VS2015 Build
============
Gameplan
--------
### Bullet

1. **Instead of `cmake`, `make -j4`**
   
   Generate VS2015 sln with `cmake` and build bullet. This works well enough without any help.

2. **Instead of `make install`**

   Copy headers and libraries to roboschool/roboschool/cpp-household/bullet_local_install. I'm currently doing this manually but should be easily automatable.

### Roboschool

1. **Inside roboschool setup.py**

   * Ignore `recompile()` and instead `cmake` a CMakeLists.txt to build and compile a VS2015 sln for cpp-household. (Ignoring can be done conditionally to keep compatibility with nix. `cmake` and `devenv` could be run automatically but not sure if I want to do this. Maybe it's better if the user runs `cmake` or `cmake-gui` and passes optional params.)
   * In `need_files` list, change cpp_household.**so** to cpp_household.**pyd**. We will build this pyd using CMakeLists and VS2015 sln. Also add dll to the list `ext` of extensions that setup.py should copy over to site-packages.
   
2. **For building cpp_household.pyd**
   
   * Create a CMakeLists.txt inside the cpp-household folder that will look for our dependencies and be used to generate our VS2015 sln. This is boring but doable and I think it's the right approach. Conditioning everything on the platform to be able to generate Makefiles for nix is more boring but also doable and probably the righter approach.
   * Fix up compile issues (duh). Most difficult would be resolving the lack of native support for OpenGL extension functions on Windows. Might be worth it to let a rendering engine handle the viewer.

Problems when building cpp_household.pyd
----------------------------------------

| Problem        |       Desc  | Related files  |
|:-------------:|:-------------|:-----|
| **Non-constant buffer sizes** | I was getting error **C2131: expression did not evaluate to a constant error** for all the RGB and Depth buffer declarations in render-glwidget.cpp. For now I'm making them all std::vector<> types. That's probably overkill but it works. | render-glwidget.cpp |
| **`near`, `far` are  macros** | `near`, `far` are  already defined in minwindef.h, which means I had to change these to `nearplane` and `farplane` for now. [Weird](https://stackoverflow.com/questions/16814409/windef-h-why-are-far-and-near-still-here-c). | render-simple.h, render-simple.cpp, render-glwidget.cpp, python-binding.cpp |
| `M_PI` is undefined | MSVC could not find `M_PI` although it is clearly defined in math.h and qmath.h. I just ended up defining it wherever I needed to. | python-binding.cpp, render-simple-primitives.cpp |
