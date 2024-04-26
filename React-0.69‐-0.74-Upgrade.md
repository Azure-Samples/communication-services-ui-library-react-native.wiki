WIP!!

# Overview

It is recommended to upgrade React-Native to 0.74 in order to leverage the updated tooling in the ecosystem.

# Android

React Native has significantly improved tooling in regards to Android. Not only is there NDK steps in the build process now, but there is new integrations for linking React Packages to android packages.

Issues have been seen when mixing/matching React Native packages with Calling Native UI, especially in regards to LibStdC++.so. Upgrading the build tooling is highly likely to resolve these conflicts by ensuring consistent compilation and inclusion of these standard libraries.

## Deprecated React.gradle

React Native used to support 

1. Upgrade to Java 17
2. Upgrade the gradle.wrapper to ### (Need to check)
3. Remove the react.gradle reference
4. Ensure the react native plugin is properly integrated into the root project and app folders

# iOS

TBD