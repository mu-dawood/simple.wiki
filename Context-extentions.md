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

* isDark
```
return true if the current theme is dark theme
```


* isLight
```
return true if the current theme is light theme
```


* isRtl
```
return true if the current directionality is rtl
```


* isLtr
```
return true if the current directionality is ltr
```

* locale
```
return the current locale
```
