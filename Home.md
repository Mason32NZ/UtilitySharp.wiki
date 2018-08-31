A jack of all trades and master of none.  
  
UtilitySharp provides helper classes with useful and powerful methods for things such as strings, datetimes, randomness, and numbers so you don’t have to reinvent the wheel. As such, UtilitySharp strives to be the one library that you will always download for every new project to save you time and make your life a little bit easier.  

I know you just want to get right into it so here is an example of UtilitySharp's `CleanAndConvert()` method converting a messy string into a `DateTime`, perfect for data from an external source where it's tidiness is not guaranteed:
```csharp
using UtilitySharp;
...
var myDateTime = StringHelper.CleanAndConvert<DateTime>("The date is 24/07/2018 01:26!", "dd/MM/yyyy HH:mm"); // Output: 24/07/2018 01:26 AM
```
For more examples and information, because UtilitySharp can do *way* more than that, click on any of the links below!

## Documentation
[StringHelper](https://github.com/Mason32NZ/UtilitySharp/wiki/StringHelper)  
[TimeHelper](https://github.com/Mason32NZ/UtilitySharp/wiki/TimeHelper)  
[RandomHelper](https://github.com/Mason32NZ/UtilitySharp/wiki/RandomHelper)  
[NumberHelper](https://github.com/Mason32NZ/UtilitySharp/wiki/NumberHelper)  
  
*Last updated for v3.0.3*