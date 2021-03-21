# simple

simplify your code with ready extension

## Boolean extentions
1. onTrue
1. onTrueOrNull
1. onFalseOrNull
1. onFalse
```dart
    final v = true;
    var res1 = v.onTrue("1"); // will return 1;
    var re2 = v.onFalse("1", "2"); // will return 2;
    
    InkWell(
      onTap: v.onTrue(() {
        print("1"); //this will be 
      }),
    );
```
## Color extentions
1. lighten
2. darken
```dart
   Colors.black.lighten(0.5);
```

## Context extentions
1. getFlexibleSpaceBarPercent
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
2. bodyText1 ... subtitle2
```dart
   Text("text", style: context.subtitle1);
```

## double extentions
1. format
```dart
   print(15.0.format()); // 15
   print(15.5.format()); // 15.50
   print(15.5.format(" sar")); // 15.50 sar
```

## duration extentions
1. format
```dart
   print(Duration(hours: 16767).format()); // one year & 11 months
   //you can also pass your own formatter or one of ready formatters 
   print(Duration(hours: 16767).format(formatter:ArabicEnglishDurationFormatter()))); // one year & 11 months
   // to create your own formatter implement `DurationFormatter`
```

## Iterable extentions
1. firstOrDefault
2. lastOrDefault
```dart
   var list = [DateTime(2000), DateTime(2001), DateTime(2002)];
   print(list.firstOrDefault()); // 2000
   print(list.firstOrDefault((i) => i.year == 2001)); // 2001
   print(list.firstOrDefault((i) => i.year == 2005)); //null
```
