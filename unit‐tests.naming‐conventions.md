---
inclusion: auto
name: unit tests naming conventions
description: naming conventions for unit tests. Use when creating or modifying unit tests.
---

## Test Project Naming Conventions

- Create unit test projects following the pattern `{ProjectName}.Tests`.

## Test Class Naming Conventions

- Name test classes using the pattern `{ClassUnderTest}Tests`.

## Test Method Naming Conventions

- Name test methods using the convention: `MethodUnderTest_Scenario_ExpectedBehavior`.

## Key Principles

- **Express specific requirements**: Test names should clearly state what requirement is being tested
- **Include input and expected result**: Names should describe both the state/input and the expected outcome
- **Write as declarative statements**: Names should read as facts that express workflows and outputs
- **Include the method name**: Prefix with the method being tested for clarity

## Variable Naming

- **Constants (strings, numbers)**: Use UPPER_SNAKE_CASE to signal fixed test values (e.g., `MAX_SIZE`, `VALID_ISBN`, `EMPTY_STRING`)
- **Local variables**: Use standard C# camelCase, with descriptive names where applicable (e.g., `existingCustomer`, `outOfStockBook`, `validDto`)
- **Result variable**: Name the variable being asserted `result` (e.g., `var result = sut.Calculate();`)
- **Expected value variable**: Name the expected comparison value `expected` (e.g., `var expected = 42;`)
- **Fakes/mocks**: Prefix with `fake` followed by the type name. For interfaces, drop the leading `I` (e.g., `fakeFile` for `IFormFile`, `fakeBookRepository` for `IBookRepository`, `fakeCustomer` for a fake `Customer`)

## Examples

```
Sum_NegativeNumberAs1stParam_ExceptionThrown()
Sum_NegativeNumberAs2ndParam_ExceptionThrown()
Sum_SimpleValues_Calculated()
Parse_OnEmptyString_ExceptionThrown()
Parse_SingleToken_ReturnsEqualToTokenValue()
```