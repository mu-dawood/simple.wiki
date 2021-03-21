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