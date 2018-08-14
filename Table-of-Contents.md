**[StringHelper](#stringhelper)**  
[CleanAndConvert](#cleanandconvert)  
[ReplaceFirst](#replacefirst)  
[ReplaceAllButFirst](#replaceallbutfirst)  
[ReplaceTheNth](#replacethenth)  
[ReplaceAllButNth](#replaceallbutnth)  
[IndexOfNth](#indexofnth)  
[DateTimeFormatStringToRegex](#datetimeformatstringtoregex)  
[IsTrueFalse](#istruefalse)  
[IsEmail](#isemail)  
[IsHtml](#ishtml)  

**[NumberHelper](#numberhelper)**  
[IsNearlyEqual](#isnearlyequal)  

**[RandomHelper](#randomhelper)**  
[RandomInt](#randomint)  
[RandomLong](#randomlong)  
[RandomFloat](#randomfloat)  
[RandomDouble](#randomdouble)  
[RandomDecimal](#randomdecimal)  
[RandomLowerChar](#randomlowerchar)  
[RandomUpperChar](#randomupperchar)  
[RandomChar](#randomchar)  
[RandomString](#randomstring)  

## StringHelper
A static class that contains useful methods related to strings.
### CleanAndConvert
**Description**  
Cleans the provided string and converts it to the provided type.
```csharp
public static T CleanAndConvert<T>(object str, string format = "")
```

**Behavior**  
If you are not expecting a list the method will return the first valid instance. For example the following code will return 5.
```csharp
StringHelper.CleanAndConvert<int>("I would give it a 5 out of 10.");
```  
For booleans it considers `true`, `T`, `yes`, `Y`, and `1` as true, and `false`, `F`, `no`, `N`, and `0` as false. It is also case insensitive.

**Arguments**  
1. **T** - Support types are: `short`, `short?`, `int`, `int?`, `long`, `long?`, `ushort`, `ushort?`, `uint`, `uint?`, `ulong`, `ulong?`, `float`, `float?`, `double`, `double?`, `decimal`, `decimal?`, `string`, `DateTime`, `DateTime?`, `bool`, `bool?`, `List<short>`, `List<int>`, `List<long>`, `List<ushort>`, `List<uint>`, `List<ulong>`, `List<float>`, `List<double>`, `List<decimal>`, `List<DateTime>`, and `List<bool>`.
2. **str** - The string or object that supports .ToString() to be cleaned and converted.  
3. **format** *(optional)* - A formatting string used for DateTime.ParseExact(). REQUIRED if converting to DateTime.

**Examples**  
```csharp
int myInt = StringHelper.CleanAndConvert<int>("I would give it a 5 out of 10."); // Output: 5
decimal myDecimal = StringHelper.CleanAndConvert<decimal>("Lat: -36.8626942, Lng: 174.5852768"); // Output: -36.8626942
bool myBool = StringHelper.CleanAndConvert<bool>("Is it true there are only two genders?"); // Output: True
DateTime myDateTime = StringHelper.CleanAndConvert<DateTime>("The date is 24/07/2018 01:26!", "dd/MM/yyyy HH:mm"); // Output: 24/07/2018 01:26 AM
```
or Lists
```csharp
List<int> myListOfInt = StringHelper.CleanAndConvert<List<int>>("1, 2, 3, 4, and 5."); // Output: { 1, 2, 3, 4, 5 }
List<DateTime> myListOfDateTime = StringHelper.CleanAndConvert<List<DateTime>>("The date was 24/07/2018 but now its 01/08/2018!", "dd/MM/yyyy"); // Output: { 24/07/2018 12:00:00 AM, 01/08/2018 12:00:00 AM }
```