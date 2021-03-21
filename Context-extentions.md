# Context extentions
* getFlexibleSpaceBarPercent
```dart
  SliverAppBar(
    flexibleSpace: Builder(
      builder: (BuildContext context) {
        return Opacity(
          opacity: context.getFlexibleSpaceBarPercent(),
        );
      },
    ),
  );
```
* bodyText1 ... subtitle2
```dart
   Text("text", style: context.subtitle1);
```