---
layout: default-layout
title: DrawingStyleId - Dynamsoft Camera Enhancer Enumerations
description: The enumeration DrawingStyleId of Dynamsoft Camera Enhancer describes the preset DrawingStyle.
keywords:  DrawingStyle, preset
needGenerateH3Content: true
needAutoGenerateSidebar: true
noTitleIndex: true
breadcrumbText: DrawingStyleId
---

# DrawingStyleId

Enumeration `DrawingStyleId` describes the preset `DrawingStyles`.

<div class="sample-code-prefix template2"></div>
   >- Objective-C
   >- Swift
   >
>
```objc
typedef NS_ENUM(NSUInteger, DSDrawingStyleId) {
    /**A preset DrawingStyle with blue stroke colour and no fill colour.*/
    DSDrawingStyleIdBlueStroke = 1,
    /**A preset DrawingStyle with green stroke colour and no fill colour.*/
    DSDrawingStyleIdGreenStroke = 2,
    /**A preset DrawingStyle with orange stroke colour and no fill colour.*/
    DSDrawingStyleIdOrangeStroke = 3,
    /**A preset DrawingStyle with yellow stroke colour and no fill colour.*/
    DSDrawingStyleIdYellowStroke = 4,
    /**A preset DrawingStyle with blue stroke colour and fill colour.*/
    DSDrawingStyleIdBlueStrokeFill = 5,
    /**A preset DrawingStyle with green stroke colour and fill colour.*/
    DSDrawingStyleIdGreenStrokeFill = 6,
    /**A preset DrawingStyle with orange stroke colour and fill colour.*/
    DSDrawingStyleIdOrangeStrokeFill = 7,
    /**A preset DrawingStyle with yellow stroke colour and fill colour.*/
    DSDrawingStyleIdYellowStrokeFill = 8
};
```
>
```swift
public enum DrawingStyleId : UInt{
    /**A preset DrawingStyle with blue stroke colour and no fill colour.*/
    case blueStroke = 1
    /**A preset DrawingStyle with green stroke colour and no fill colour.*/
    case greenStroke = 2
    /**A preset DrawingStyle with orange stroke colour and no fill colour.*/
    case orangeStroke = 3
    /**A preset DrawingStyle with yellow stroke colour and no fill colour.*/
    case yellowStroke = 4
    /**A preset DrawingStyle with blue stroke colour and fill colour.*/
    case blueStrokeFill = 5
    /**A preset DrawingStyle with green stroke colour and fill colour.*/
    case greenStrokeFill = 6
    /**A preset DrawingStyle with orange stroke colour and fill colour.*/
    case orangeStrokeFill = 7
    /**A preset DrawingStyle with yellow stroke colour and fill colour.*/
    case yellowStrokeFill = 8
}
```
