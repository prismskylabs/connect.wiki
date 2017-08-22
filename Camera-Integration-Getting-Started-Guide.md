## Introduction

This guide shows how to create application to send data to Prism servers. See [this document](https://github.com/prismskylabs/connect/wiki/Camera-Integration-Overview) for list of terms and definitions.

Connect SDK comes prebuilt for several platforms: Linux, MacOS and iOS. This guide shows how to build Connect SDK for other platforms.

### Connect SDK Folders Structure

Connect SDK has the following folders and files

    <SDK Root>
      ext/                  - dependencies. Some are stored within SDK, some are loaded from artifactory
        boost_<platform>_<version> - downloaded
        catch-1.9.1         - stored
        curl_<platform>_<version> - downloaded
        easylogging-8.91    - stored
        opencv_<platform>_<version> - downloaded
        rapidjson-1.1.0     - stored
      include/
        private/
          <private-headers> - you don't want to depend on this
        <public-headers>    - only public headers are available for prebuilt / installed SDK
      platforms/
        ios/
        linux/
        macos/
        shared/             - files used on more, than one platform
          examples/         
          tests/
          shared.cmake
        <your-platform>
          CMakeLists.txt    - platform-specific build file
          deps.cmake        - if present, adds new and/or overrides dependencies from root deps.cmake
          download.txt      - if present, describes when and from what URL were downloaded file(s)
                              present in this directory
          LICENSE.txt       - if present, may specify more restrictive license, than whole SDK, for
                              files inside <your-platform> folder.
          set-env.sh        - if present, is called before calling cmake to e.g. specify paths to cross-compiler
          toolchain.cmake   - must be present, if cross-compiling
      src/                  
      build.sh              - run this to build SDK, provides some conveniences compared to bare cmake
      CMakeLists.txt
      ConnectSDKConfig.h.in - defines SDK version macros based on values from version.cmake
      deps.cmake            - specifies artifactory URL and name-version pairs for downloadable dependencies.
                              Platform may add new or override existing values in platforms/<platform>/deps.cmake
      LICENSE.txt
      README.md
      version.cmake         - SDK version. You aren't supposed to change it.

## Building Connect SDK

To build Connect SDK for target platform, one has to build SDK dependencies for that platform first. One has to build boost and libcurl. Our recommendation is to build static libraries and put headers and libraries (as if you installed them) inside <Connect SDK root>/ext folder, using catch or easylogging as examples for folder naming and structure.

You should create files, discussed below, in <Connect SDK root>/platforms/<target platform> folder.

Once you built dependencies, you should create CMakeLists.txt for target platform. To help you, there is <Connect SDK root>/platforms/shared/shared.cmake containing helper functions and macros. See build files for linux, macos and ios as an example.

If cross-compiling, you should create toolchain.cmake. Remember to define PRISM_PLATFORM in toolchain.cmake, e.g. if your platform is axis-mips SET(PRISM_PLATFORM axis-mips). Platform name should be exactly the name of the parent folder.

## Building Application

Our recommendation is to have app sources in Connect SDK source tree under \<Connect SDK root\>/platforms/\<target platform\>/\<app name\> folder and build the app together with Connect SDK using cmake.

Another option is to use Connect SDK library and public headers as well as dependencies headers and library files in your own project. This way you may use any build system and/or IDE.

## Sample Applications

### Application Skeleton

## References