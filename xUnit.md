# Nuget Packages:
xUnit
xunit.runner.visualstudio
xunit.runner.console

Fact attribute for test method

Testing in console (run from test project directory):
> dotnet test

# Asserts
Assert.Equals

## Strings
Assert.Equals(string1, string2, ignoreCase:true) - for case insensitive string comparison
Assert.StartsWith
Assert.EndsWith
Assert.Matches(regex, stringToTest)

## Null check
Assert.Null(value)
Assert.NotNull(value)

## Collections
Assert.All(collectionToTest, Action)

## Range of values
Assert.InRange

## Exceptions
var exceptionDetails = Assert.Throws<ArgumentException>(() => instance.method())
Assert.Equal("Exception Message", exceptionDetails.Message)

## Object type
Assert.IsType<Type>(instance)

# Grouping Tests
Trait attribute
[Trait("Category1", "Category1")]

# Sharing Context Between Tests
IClassFixture

# ParallelExecution of Tests

# Theory attribute
```csharp
[Theory]
[InlineData(1, true)]
[InlineData(100, false)]
public void TestMethod(int value, bool result)
{
...
}

public static class TestDataShare
{
  public static IEnumerable<object[]> IsOddOrEvenData {
    get {
      yeld return new object[] {1, true};
      yeld return new object[] {200, false};
    }
  }
}

[Theory]
[MemberData(nameof(TestDataShare.IsOddOrEvenData), MemberType = typeof(TestDataShare))]
```