# Iterable extentions
* firstOrDefault

```dart
   var list = [DateTime(2000), DateTime(2001), DateTime(2002)];
   print(list.firstOrDefault()); // 2000
   print(list.firstOrDefault((i) => i.year == 2001)); // 2001
   print(list.firstOrDefault((i) => i.year == 2005)); //null
```

* lastOrDefault

```dart
   var list = [DateTime(2000), DateTime(2001), DateTime(2002)];
   print(list.lastOrDefault()); // 2002
   print(list.lastOrDefault((i) => i.year == 2001)); // 2001
   print(list.lastOrDefault((i) => i.year == 2005)); //null
```


* indexedForEach

```dart
  final list = [5, 7, 13, 27, 35, 50];
  list.indexedForEach(
      (index, element) => print('$index x $element = ${index * element}'));

  ///Output:
  /// 0 x 5 = 0
  /// 1 x 7 = 7
  /// 2 x 13 = 26
  /// 3 x 27 = 81
  /// 4 x 35 = 140
  /// 5 x 50 = 250


```

* indexedMap

```dart
  final list = ["Egypt", "Spain", "France"];
  final newList =
      list.indexedMap((index, element) => '${index + 1}. $element.');
  newList.forEach(print);

  ///Output:
  /// 1. Egypt.
  /// 2. Spain.
  /// 3. France.

```
