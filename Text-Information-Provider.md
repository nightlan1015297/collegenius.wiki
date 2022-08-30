## Introduction
**TextInformationProvider** provides an labeled text information.

See The implementation of TextInformationProvider : [Implement](https://github.com/nightlan1015297/collegenius/blob/master/lib/ui/common_widgets/TextInformationProvider.dart)
## Quick View
<div align="center">

|<img height="100" alt="截圖 2022-08-30 下午9 17 25" src="https://user-images.githubusercontent.com/46278533/187447133-afdbf48b-0906-493f-b7cc-420891a2c190.png">|<img height="100" alt="截圖 2022-08-30 下午9 23 20" src="https://user-images.githubusercontent.com/46278533/187448354-d699b85c-051f-448e-a99b-c7fd3e44f486.png">|
|--|--|

</div>

## Description 
As figure shown the widget provide a label to describe what information it is going to provide and the text information.
This widget is widely use in Collegenius. Provide text information to the user.

## Usage
The constructor of TextInformationProvider:
```dart
TextInformationProvider({
    Key? key,
    required this.label,
    required this.information,
    this.labelTexttheme,
    this.informationTexttheme,
    this.mainAxisAlignment = MainAxisAlignment.center,
    this.informationTextOverFlow = TextOverflow.ellipsis,
    this.labelTextOverFlow = TextOverflow.ellipsis,
    this.informationMaxLines,
    this.informationPadding,
    this.labelMaxLines,
    this.selectable = false,
  })
```

Two `String` variable `label` and `information` is required to provide TextInformationProvider widget.
Other variables: 
|name|type|default|description|
|--|--|--|--|
| mainAxisAlignment | `MainAxisAlignment` |`MainAxisAlignment.center`|The alignment of Column that wraps label text and information text.|
| labelTexttheme | `TextStyle` |`labelLarge`| Specified the text style of label text. |
| informationTexttheme | `TextStyle` |`headline6`|Specified the text style of information text. | 
| labelTextOverFlow | `TextOverflow` | `TextOverflow.ellipsis`| The LebelText's TextOverflow property. If set to `TextOverflow.visible`, need to prevent RenderFlexOverFlow Error |
| informationTextOverFlow | `TextOverflow` | `TextOverflow.ellipsis` | The InformationText's TextOverflow property. If set to `TextOverflow.visible`, need to prevent RenderFlexOverFlow Error| 
| informationPadding | `EdgeInsets` |`EdgeInsets.zero`| Specified padding of information text. Sometimes add only left padding can create hierarchy effect. | 
| informationMaxLines | `int` |`null`| Specified the max line of information text. |
| labelMaxLines | `int` |`null`| Specified the max line of label text.  |
| selectable | `bool` |`false`| Makes information text selectable. Sometimes it is good to make information text selectable, makes user easy to share message. |
