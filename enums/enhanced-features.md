---
layout: default-layout
title: EnhancedFeatures - Dynamsoft Camera Enhancer Enumerations
description: The enumeration EnhancedFeatures of Dynamsoft Camera Enhancer describes the features of camera enhancer.
keywords:  Camera enhancer features
needGenerateH3Content: true
needAutoGenerateSidebar: true
noTitleIndex: true
breadcrumbText: EnhancedFeatures
---

# EnhancedFeatures

Enumeration `EnhancedFeatures` indicates the advanced features of Dynamsoft Camera Enhancer.

- `Frame Filter`: The frame sharpness filter feature of DCE. By enabling this feature, the low-quality frame will be recognized and discarded automatically.
- `Sensor Control`: The sensor filter feature of DCE. By enabling this feature, the frames will be discarded automatically while the device is shaking.
- `Enhanced Focus`: The enhanced focus feature. DCE will support the camera in triggering auto-focus.
- `Auto Zoom`: The auto-zoom feature of DCE. By enabling this feature, the camera will automatically zoom in to the interest area.
- `Smart Torch`: Add a smart torch on the UI. The torch will be hidden when the environment brightness is high and displayed when the brightness is low.

<div class="sample-code-prefix template2"></div>
   >- JavaScript
   >- Android
   >- Objective-C
   >- Swift
   >
>
```javascript
export enum EnumEnhancedFeatures {
   // Enable Dynamsoft powered auto-focus control.
   EF_ENHANCED_FOCUS = 0x04,
   // Enable Dynamsoft powered auto-zoom in/out control
   EF_AUTO_ZOOM = 0x10,
   // Enable the tap-to-focus feature.
   EF_TAP_TO_FOCUS = 0x40
}
```
>
```java
@Retention(RetentionPolicy.CLASS)
public @interface EnumEnhancerFeatures {
   //Enable the Frame filter feature of DCE
   public static final int EF_FRAME_FILTER = 0x01;
   //Enable the sensor control feature of DCE
   public static final int EF_SENSOR_CONTROL = 0x02;
   //Enable the camera focus features of DCE
   public static final int EF_ENHANCED_FOCUS = 0x04;
   //Enable the autozoom feature
   public static final int EF_AUTO_ZOOM = 0x08;
   //Enable the smart torch button
   public static final int EF_SMART_TORCH = 0x10;
   // Enable all.
   public static final int EF_ALL = 0x1F;
}
```
>
```objc
typedef NS_OPTIONS(NSUInteger, DSEnhancedFeature)
{
   /**
    * Enable frame filter feature of the camera enhancer to filter out the low-quality frames.
    */
   DSEnhancedFeatureFrameFilter = 0X01,
   /**
    * Enable sensor control to filter out all the frames when the device is shaking.
    */
   DSEnhancedFeatureSensorControl = 0X02,
   /**
    * Enhanced focus helps low-end devices on focusing.
    */
   DSEnhancedFeatureEnhancedFocus = 0X04,
   /**
    * Enable the camera zoom-in automatically when barcode is far away.
    */
   DSEnhancedFeatureAutoZoom = 0X08,
   /**
    * Display a torch button when the environment light is low.
    */
   DSEnhancedFeatureSmartTorch = 0X10,
   /**
    * Enable all the enhanced features.
    */
   DSEnhancedFeatureAll = NSUIntegerMax
};
```
>
```swift
public struct EnhancedFeature : OptionSet {
   public let rawValue: UInt
   public init(rawValue: UInt)
   /**
    * Enable frame filter feature of the camera enhancer to filter out the low-quality frames.
    */
   public static let frameFilter: EnhancedFeature  // 1 << 0
   /**
    * Enable sensor control to filter out all the frames when the device is shaking.
    */
   public static let sensorControl: EnhancedFeature  // 1 << 1
   /**
    * Enhanced focus helps low-end devices on focusing.
    */
   public static let enhancedFocus: EnhancedFeature  // 1 << 2
   /**
    * Enable the camera zoom-in automatically when barcode is far away.
    */
   public static let autoZoom: EnhancedFeature  // 1 << 3
   /**
    * Display a torch button when the environment light is low.
    */
   public static let smartTorch: EnhancedFeature  // 1 << 4
   /**
    * Enable all the enhanced features.
    */
   public static let all: EnhancedFeature  // UInt.max
}
```
