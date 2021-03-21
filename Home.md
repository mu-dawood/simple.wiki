# simple

simplify your code with ready extension

## [String extensions](/String-extensions)
## [Boolean extentions](Boolean-extentions)

## Color extentions
* lighten
* darken
```dart
   Colors.black.lighten(0.5);
```

## Context extentions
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

## double extentions
* format
```dart
   print(15.0.format()); // 15
   print(15.5.format()); // 15.50
   print(15.5.format(" sar")); // 15.50 sar
```

## duration extentions
* format
```dart
   print(Duration(hours: 16767).format()); // one year & 11 months
   //you can also pass your own formatter or one of ready formatters 
   print(Duration(hours: 16767).format(formatter:ArabicEnglishDurationFormatter()))); // one year & 11 months
   // to create your own formatter implement `DurationFormatter`
```

## Iterable extentions
* firstOrDefault
* lastOrDefault
```dart
   var list = [DateTime(2000), DateTime(2001), DateTime(2002)];
   print(list.firstOrDefault()); // 2000
   print(list.firstOrDefault((i) => i.year == 2001)); // 2001
   print(list.firstOrDefault((i) => i.year == 2005)); //null
```

## Timer extentions
* onActive
* onActiveOrNull
* onActiveOrNull
* onActiveOrNull
