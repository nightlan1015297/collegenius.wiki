## Introduction
**TextInformationProvider** provides an labeled text information.

See The implementation of TextInformationProvider : [Implement](https://github.com/nightlan1015297/collegenius/blob/master/lib/ui/common_widgets/TextInformationProvider.dart)
## Quick View
<div align="center">

|<img height="100" alt="截圖 2022-08-30 下午10 02 29" src="https://user-images.githubusercontent.com/46278533/187457641-41cfcab0-b856-48fd-8326-6bd6e679385a.png">|<img height="100" alt="截圖 2022-08-30 下午10 01 38" src="https://user-images.githubusercontent.com/46278533/187457659-5747dcba-4ee8-455d-a88a-d06c1ce51ee2.png">|<img height="100" alt="截圖 2022-08-30 下午10 02 10" src="https://user-images.githubusercontent.com/46278533/187457666-7b377c21-19cb-4e6a-b764-d80d19273ac2.png">|
|--|--|--|

</div>

## Description 
As figure shown the widget provide a label to describe what information it is going to provide and the label information.
This widget provides category or status information to the user.

## Usage
The constructor of TextInformationProvider:
```dart
IconInformationProvider({
    Key? key,
    required this.label,
    required this.informationIcon,
    this.labelTexttheme,
    this.mainAxisAlignment = MainAxisAlignment.center,
    this.labelTextOverFlow = TextOverflow.ellipsis,
    this.labelMaxLines,
  }) 
```

A `String` variable `label` and a `Icon` `informationIcon` is required to provide IconInformationProvider widget.
Other variables: 
|name|type|default|description|
|--|--|--|--|
| mainAxisAlignment | `MainAxisAlignment` |`MainAxisAlignment.center`|The alignment of Column that wraps label text and information icon.|
| labelTexttheme | `TextStyle` |`labelLarge`| Specified the text style of label text. |
| labelTextOverFlow | `TextOverflow` | `TextOverflow.ellipsis`| The LebelText's TextOverflow property. If set to `TextOverflow.visible`, need to prevent RenderFlexOverFlow Error |
| labelMaxLines | `int` |`null`| Specified the max line of label text.  |
