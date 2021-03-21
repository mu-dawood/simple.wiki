# simple

simplify your code with ready extension

## [String extensions](/String-extensions)
## [Boolean extentions](Boolean-extentions)
## [Color extentions](Color-extentions)
## [Context extentions](/Context-extentions)
## [double extentions](/double-extentions)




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
