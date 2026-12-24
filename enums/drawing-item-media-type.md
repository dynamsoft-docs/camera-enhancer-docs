---
layout: default-layout
title: DrawingItemMediaType - Dynamsoft Camera Enhancer Enumerations
description: The enumeration DrawingItemMediaType of Dynamsoft Camera Enhancer describes the media type of DrawingItems.
keywords:  DrawingItem, media type
needGenerateH3Content: true
needAutoGenerateSidebar: true
noTitleIndex: true
breadcrumbText: DrawingItemMediaType
---

# DrawingItemMediaType

The enumeration `DrawingItemMediaType` describes the media type of DrawingItems.

<div class="sample-code-prefix template2"></div>
   >- JavaScript
   >- Android
   >- Objective-C
   >- Swift
   >
>
```javascript
export enum EnumDrawingItemMediaType {
   /** The media type of the DrawingItem is rectangle.*/
   DIMT_RECTANGLE = 1,
   /** The media type of the DrawingItem is quadrilateral.*/
   DIMT_QUADRILATERAL = 2,
   /** The media type of the DrawingItem is text.*/
   DIMT_TEXT = 4,
   /** The media type of the DrawingItem is arc.*/
   DIMT_ARC = 8,
   /** The media type of the DrawingItem is image.*/
   DIMT_IMAGE = 16,
   /** The media type of the DrawingItem is polygon.*/
   DIMT_POLYGON = 32,
   /** The media type of the DrawingItem is line.*/
   DIMT_LINE = 64,
   /** The media type of the DrawingItem is group.*/
   DIMT_GROUP = 128
}
```
>
```java
@Retention(RetentionPolicy.CLASS)
public @interface EnumDrawingItemMediaType {
   // The media type of the DrawingItem is rectangle.
   public static final int DIMT_RECTANGLE = 1;
   // The media type of the DrawingItem is quadrilateral.
   public static final int DIMT_QUADRILATERAL = 2;
   // The media type of the DrawingItem is text.
   public static final int DIMT_TEXT = 4;
   // The media type of the DrawingItem is line.
   public static final int DIMT_LINE = 8;
   // The media type of the DrawingItem is arc.
   public static final int DIMT_ARC = 16;
}
```
>
```objc
typedef NS_ENUM(NSUInteger, DSDrawingItemMediaType) {
   /**
    * The media type of the DrawingItem is rectangle.
    */
   DSDrawingItemMediaTypeRectangle = 1,
   /**
    * The media type of the DrawingItem is quadrilateral.
    */
   DSDrawingItemMediaTypeQuadrilateral = 2,
   /**
    * The media type of the DrawingItem is text.
    */
   DSDrawingItemMediaTypeText = 4,
   /**
    * The media type of the DrawingItem is line.
    */
   DSDrawingItemMediaTypeLine = 8,
   /**
    * The media type of the DrawingItem is arc.
    */
   DSDrawingItemMediaTypeArc = 16
};
```
>
```swift
public enum DrawingItemMediaType : UInt{
   /**
    * The media type of the DrawingItem is rectangle.
    */
   case rectangle = 1
   /**
    * The media type of the DrawingItem is quadrilateral.
    */
   case quadrilateral = 2
   /**
    * The media type of the DrawingItem is text.
    */
   case text = 4
   /**
    * The media type of the DrawingItem is line.
    */
   case line = 8
   /**
    * The media type of the DrawingItem is arc.
    */
   case arc = 16
}
```
