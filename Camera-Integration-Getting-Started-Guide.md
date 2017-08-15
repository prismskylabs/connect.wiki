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
        shared/
          examples/
          tests/
          shared.cmake
        <your-platform>
          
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



## Building Application
## References