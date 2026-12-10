# mulle-hexcolor

#### 🌈 mulle-hexcolor converts between color models

This library defines a `CGHexColor` which is a 32bit RGBA
representation as used in CSS or HTML. It's a transport representation so to
speak. There are no computations defined for CGHexColor.




| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/mulle-gfx/mulle-hexcolor.svg) [![Build Status](https://github.com/mulle-gfx/mulle-hexcolor/workflows/CI/badge.svg)](//github.com/mulle-gfx/mulle-hexcolor/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for mulle-hexcolor](https://deepwiki.com/mulle-gfx/mulle-hexcolor)


#### Color creation

| Name                          | Description
| ------------------------------|-------------------------
| CGHexColorMake                | shortcut for CGHexColorMakeWithRGBA
| CGHexColorMakeWithRGB         | calls CGColorMakeRGBA which alpha 1.0
| CGHexColorMakeWithRGBA        | the most basic color construction function
| CGHexColorMakeWithRGBAComponents | create a `CGHexColor` from a float `rgba[4]` array
| CGHexColorGetRGBAComponents   | unpack a `CGHexColor` into a float `rgba[4]` array
| CGHexColorMakeWithCommonName  | create color from HTML name (e.g. "alizarin-crimson")


## Documentation & Guides

* [API Summary](asset/dox/api/toc)
* [Coder Guide](asset/howto/coder/mulle-hexcolor)

## Usage

A color as a plain integer: R<<24, G<<16, B<<8, A. No floating point, no
computations — just a compact, lossless "transport" representation:

``` c
#include <mulle-hexcolor/mulle-hexcolor.h>

int  main( void)
{
   CGHexColor  c = CGHexColorMakeWithRGBA( 1.0f, 0.5f, 0.0f, 1.0f);

   printf( "0x%08lx\n", (unsigned long) c);   /* 0xff8000ff */

   float  rgba[ 4];
   CGHexColorGetRGBAComponents( c, rgba);
   return( 0);
}
```


### You are here

![Overview](overview.dot.svg)





## Add





### Add mulle-hexcolor as a cmake subproject

In your code include its header:

``` c
#include <mulle-hexcolor/mulle-hexcolor.h>
```

Add mulle-hexcolor and its dependencies to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

include_directories( SYSTEM "${CMAKE_BINARY_DIR}/include")

set( STDTHREADS_TAG "master" CACHE STRING "branch or tag to fetch stdthreads from")

FetchContent_Declare( STDTHREADS
   GIT_REPOSITORY 
   GIT_TAG        "${STDTHREADS_TAG}")
FetchContent_MakeAvailable( STDTHREADS)

set( PTHREAD_TAG "master" CACHE STRING "branch or tag to fetch pthread from")

FetchContent_Declare( PTHREAD
   GIT_REPOSITORY 
   GIT_TAG        "${PTHREAD_TAG}")
FetchContent_MakeAvailable( PTHREAD)

set( MULLE__CORE_TAG "master" CACHE STRING "branch or tag to fetch mulle-core from")

FetchContent_Declare( MULLE__CORE
   GIT_REPOSITORY https://github.com/mulle-core/mulle-core.git
   GIT_TAG        "${MULLE__CORE_TAG}")
FetchContent_MakeAvailable( MULLE__CORE)

set( MULLE__HEXCOLOR_TAG "master" CACHE STRING "branch or tag to fetch mulle-hexcolor from")

FetchContent_Declare( MULLE__HEXCOLOR
   GIT_REPOSITORY https://github.com/mulle-gfx/mulle-hexcolor.git
   GIT_TAG        "${MULLE__HEXCOLOR_TAG}")
FetchContent_MakeAvailable( MULLE__HEXCOLOR)

target_link_libraries( ${PROJECT_NAME} PUBLIC mulle-hexcolor)
```

Or add to your mulle-sde project with:

``` sh
mulle-sde add github:mulle-gfx/mulle-hexcolor
```

## Install

Use [mulle-sde](https://mulle-sde.github.io/) to build and install mulle-hexcolor and all dependencies:

``` sh
mulle-sde install --prefix /usr/local \
   https://github.com/mulle-gfx/mulle-hexcolor/archive/latest.tar.gz
```

### Manual Installation

Install the requirements:

| Requirements                                 | Description
|----------------------------------------------|-----------------------
| [mulle-core](https://github.com/mulle-core/mulle-core)             | 🌋 Amalgamated library of mulle-core + mulle-concurrent + mulle-c

Download the latest [tar](https://github.com/mulle-gfx/mulle-hexcolor/archive/refs/tags/latest.tar.gz) or [zip](https://github.com/mulle-gfx/mulle-hexcolor/archive/refs/tags/latest.zip) archive and unpack it.

Install **mulle-hexcolor** into `/usr/local` with [cmake](https://cmake.org):

``` sh
PREFIX_DIR="/usr/local"
cmake -B build                               \
      -DMULLE_SDK_PATH="${PREFIX_DIR}"       \
      -DCMAKE_INSTALL_PREFIX="${PREFIX_DIR}" \
      -DCMAKE_PREFIX_PATH="${PREFIX_DIR}"    \
      -DCMAKE_BUILD_TYPE=Release &&
cmake --build build --config Release &&
cmake --install build --config Release
```


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  



