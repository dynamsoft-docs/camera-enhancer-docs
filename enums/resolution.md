---
layout: default-layout
title: Resolution - Dynamsoft Camera Enhancer Enumerations
description: The enumeration Resolution of Dynamsoft Camera Enhancer describes the resolution.
keywords:  Resolution
needGenerateH3Content: true
needAutoGenerateSidebar: true
noTitleIndex: true
breadcrumbText: Resolution
---

# EnumResolution

Enumeration `Resolution` describes the resolution.

<div class="sample-code-prefix template2"></div>
   >- Android
   >- Objective-C
   >- Swift
   >
>
```java
@IntDef({RESOLUTION_AUTO,RESOLUTION_480P,RESOLUTION_720P,RESOLUTION_1080P,RESOLUTION_2K,RESOLUTION_4K,RESOLUTION_MAX})
@Retention(RetentionPolicy.CLASS)
public @interface EnumResolution {
   // Auto choose resolution, expected 1080P, if can't choose, choose first lower than 1080P.
   public static final int RESOLUTION_AUTO = 0;
   // 480P
   public static final int RESOLUTION_480P = 1;
   // 720P
   public static final int RESOLUTION_720P = 2;
   // 1080P
   public static final int RESOLUTION_1080P = 3;
   // 2K
   public static final int RESOLUTION_2K = 4;
   // 4K
   public static final int RESOLUTION_4K = 5;
   // The maximum supported resolution. Commonly used for photo capturing.
   public static final int RESOLUTION_MAX = 6;
}
```
>
```objc
typedef NS_ENUM(NSInteger, DSResolution)
{
   /**
    * Set the video streaming to the auto selected resolution.
    */
   DSResolutionAuto = 0,
   /**
    * Set the video streaming to the 480P resolution.
    */
   DSResolution480P = 1,
   /**
    * Set the video streaming to the 720P resolution.
    */
   DSResolution720P = 2,
   /**
    * Set the video streaming to the 1080P resolution.
    */
   DSResolution1080P = 3,
   /**
    * Set the video streaming to the 4K resolution.
    */
   DSResolution4K = 4,
   /**
    * The maximum supported resolution. Commonly used for photo capturing.
    */
   DSResolutionMax = 5
};
```
>
```swift
public enum Resolution : Int{
   /**
    * Set the video streaming to the auto selected resolution.
    */
   case resolutionAuto = 0
   /**
    * Set the video streaming to the 480P resolution.
    */
   case resolution480P = 1
   /**
    * Set the video streaming to the 720P resolution.
    */
   case resolution720P = 2
   /**
    * Set the video streaming to the 1080P resolution.
    */
   case resolution1080P = 3
   /**
    * Set the video streaming to the 4K resolution.
    */
   case resolution4K = 4
   /**
    * The maximum supported resolution. Commonly used for photo capturing.
    */
   case resolutionMax = 5
}
```
