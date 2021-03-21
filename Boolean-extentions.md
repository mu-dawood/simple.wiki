# Boolean extentions
*  onTrue
* onTrueOrNull
* onFalseOrNull
* onFalse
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