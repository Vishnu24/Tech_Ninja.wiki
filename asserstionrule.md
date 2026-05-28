---
inclusion: auto
name: unit tests assertion rules
description: assertion rules for unit tests. Use when creating or modifying unit tests.
---

# Assertion Rules

## Best Practices

- **One logical assertion per test** - each test should verify one behavior/scenario
- **When multiple asserts verify properties of a single result, wrap them in `Assert.All`** - this ensures all assertions run even if one fails, and keeps the test focused on one logical outcome
- **Never mix different behaviors in the same test** - each side effect, repository call, or distinct outcome must have its own dedicated test method
- **Assert on specific values, not just existence** - verify exact expected values, not just null/not-null
- **Use the most specific assertion available** - prefer specialized assertions over generic ones (e.g., `Assert.Empty` over `Assert.Equal(0, collection.Count)`)
- **Avoid conditional logic in assertions** - tests should have a single, deterministic path
- **Assert on behavior, not implementation** - test what the code does, not how it does it
- **Put assertions at the end** - follow Arrange-Act-Assert pattern strictly
- **Avoid try-catch around assertions** - let xUnit handle exceptions natively with `Assert.Throws<T>`
- **Prefer specific assertions over `Assert.True`** - they provide better failure messages
- **Use `Assert.All` for collection assertions** - ensures all items are validated even if one fails

## Examples

**Good - Multiple asserts for one result using Assert.All:**
```csharp
[Fact]
public void CreateUser_ValidInput_ReturnsUserWithCorrectProperties()
{
    var user = CreateUser("John", "Doe", 30);

    Assert.All(new Action[]
    {
        () => Assert.Equal("John", user.FirstName),
        () => Assert.Equal("Doe", user.LastName),
        () => Assert.Equal(30, user.Age),
        () => Assert.True(user.IsActive),
    }, assert => assert());
}
```

**Also good - Assert.All for verifying mapped properties:**
```csharp
[Fact]
public void CreateAddress_ValidDto_MapsAllFieldsCorrectly()
{
    var address = CreateAddress(dto);

    Assert.All(new Action[]
    {
        () => Assert.Equal("123 Main St", address.AddressLine1),
        () => Assert.Equal("Springfield", address.City),
        () => Assert.Equal("IL", address.State),
    }, assert => assert());
}
```

**Bad - Multiple asserts without Assert.All:**
```csharp
[Fact]
public void CreateUser_ValidInput_ReturnsUserWithCorrectProperties()
{
    var user = CreateUser("John", "Doe", 30);

    // Bad: if the first assert fails, the rest never run
    Assert.Equal("John", user.FirstName);
    Assert.Equal("Doe", user.LastName);
    Assert.Equal(30, user.Age);
}
```

**Bad - Testing different behaviors in one test:**
```csharp
[Fact]
public void CreateAddress_CustomerNotFound_CreatesNewCustomerAndAddress() // Too broad
{
    // Bad: verifying three separate side effects in one test
    A.CallTo(() => customerRepo.AddAsync(A<Customer>.Ignored)).MustHaveHappenedOnceExactly();
    A.CallTo(() => customerRepo.SaveChangesAsync()).MustHaveHappenedOnceExactly();
    A.CallTo(() => addressRepo.AddAsync(A<Address>.Ignored)).MustHaveHappenedOnceExactly();
}
```

**Good - Specific assertions:**
```csharp
Assert.Empty(collection);
Assert.Contains("error", text);

// Bad - too generic
Assert.Equal(0, collection.Count);
Assert.True(text.IndexOf("error") >= 0);
```

**Good - Exception assertions:**
```csharp
Assert.Throws<ArgumentException>(() => ParseValue(""));
```

**Good - Collection assertions with `Assert.All`:**
```csharp
Assert.All(users, user => Assert.False(string.IsNullOrEmpty(user.Name)));
```