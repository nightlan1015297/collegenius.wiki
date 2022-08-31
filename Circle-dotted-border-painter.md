## Introduction
**CircleDottedBorderPainter** provides a `CustomPainter` that paints the dotted circle border.
This class extends 'CustomPainter' class, and can not be directly put into the widget tree, to use this please use 'CustomPaint' and specified the painter to this class.

For example: 
```dart
CustomPaint(
    painter: CircleDottedBorderPainter(radius: 70),
)
```

See The implementation of CircleDottedBorderPainter: [Implement](https://github.com/nightlan1015297/collegenius/blob/master/lib/ui/common_widgets/circle_dotted_border_painter.dart)
## Quick View
<div align="center">

<img height="100" alt="截圖 2022-08-30 下午9 17 25" src="https://user-images.githubusercontent.com/46278533/187613270-f1dd24e8-bbfb-4f56-b33e-0ba8b50e6f1b.jpg">

</div>

## Description 
The figure shows that the CircleDottedBorderPainter paints a dotted circle border.

Notice ! this widget did not include the icon in its center. 

To accomplish the effect as the figure shown, use `Stack` to wrap the `Icon`and 'CustomPaint' together.

For example: 
```dart
Stack(
    alignment: Alignment.center,
    children: [
        Padding(
            padding: const EdgeInsets.fromLTRB(15, 0, 15, 30),
            child: Icon(
                Icons.warning_amber,
                color: Color.fromARGB(255, 255, 187, 28),
                size: 120,
            ),
        ),
        CustomPaint(painter: CircleDottedBorderPainter(radius: 70))
    ],
)
```

Usually, I will recommend you wrap Icon with Padding because simply placing the Icon in the center of the CircleDottedBorderPainter just did not seem very good. Like the warning Icon in the example, it is not vertical symmetry, if you placed it right in the center the visual look will look like the Icon is downward not in the center.

## Usage
The constructor of TextInformationProvider:
```dart
const CircleDottedBorderPainter({
    required this.radius,
    this.colors,
})
```

A `double` variable `radius` is required to provide CircleDottedBorderPainterwidget.

`radius`: Specified the radius of CircleDottedBorderPainter.
Other variables: 
|name|type|default|description|
|--|--|--|--|
| colors| `Color` |`Color.fromARGB(255, 255, 187, 28)` (orange)|The color of CircleDottedBorderPainter.|

