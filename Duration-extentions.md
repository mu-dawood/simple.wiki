# duration extentions
* format
```dart
   print(Duration(hours: 16767).format()); // one year & 11 months
   //you can also pass your own formatter or one of ready formatters 
   print(Duration(hours: 16767).format(formatter:ArabicEnglishDurationFormatter()))); // one year & 11 months
   // to create your own formatter implement `DurationFormatter`
```