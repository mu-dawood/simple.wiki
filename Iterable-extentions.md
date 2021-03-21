# Iterable extentions
* firstOrDefault
* lastOrDefault
```dart
   var list = [DateTime(2000), DateTime(2001), DateTime(2002)];
   print(list.firstOrDefault()); // 2000
   print(list.firstOrDefault((i) => i.year == 2001)); // 2001
   print(list.firstOrDefault((i) => i.year == 2005)); //null
```
