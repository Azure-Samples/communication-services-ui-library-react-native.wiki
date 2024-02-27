## iOS 

### pod install failing on latest iOS version on or after 17
If you are seeing the following error when trying to build or install pod, then you have to update your cocoapod version. 
Error: DT_TOOLCHAIN_DIR cannot be used to evaluate LIBRARY_SEARCH_PATHS, use TOOLCHAIN_DIR instead

To update the DT_TOOLCHAIN_DIR to TOOLCHAIN_DIR, add below in your podfile, 

```post_install do |installer|

  installer.aggregate_targets.each do |target|
    target.xcconfigs.each do |variant, xcconfig|
    xcconfig_path = target.client_root + target.xcconfig_relative_path(variant)
    IO.write(xcconfig_path, IO.read(xcconfig_path).gsub("DT_TOOLCHAIN_DIR", "TOOLCHAIN_DIR"))
    end
end

  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      if config.base_configuration_reference.is_a? Xcodeproj::Project::Object::PBXFileReference
        xcconfig_path = config.base_configuration_reference.real_path
        IO.write(xcconfig_path, IO.read(xcconfig_path).gsub("DT_TOOLCHAIN_DIR", "TOOLCHAIN_DIR"))
      end
  end
```

Please run the below command to update your cocoapod.
`brew upgrade cocoapods`

Then run pod update with,

`pod install --repo-update`
To install pod manually, follow the below series of commands,

`cd ios`

`rm Podfile.lock`

`rm -rf Pods`

`pod cache clean --all`

`pod deintegrate`

`pod setup`

`pod install`


If you still encounter similar error, then you have to replace the DT_TOOLCHAIN_DIR with TOOLCHAIN_DIR manually. 
Go to project search and search for DT_TOOLCHAIN_DIR and replace manually one by one with TOOLCHAIN_DIR.


## Android

