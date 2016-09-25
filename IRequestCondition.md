# IRequestCondition

## Summary
IRequestCondition is a common interface for conditional objects. Conditional objects are used with some 
handlers/filters to determine whether a particular request will be handled, by inspecting properties of the 
request and returning a boolean indicating what to do.

Custom request conditions can be built using this interface. However a number of conditional objects already 
exist, such as the [AuthorityRequestCondition](AuthorityRequestCondition.md). For combining existing 
conditional objects together easily you can use the [AndRequestCondition](AndRequestCondition.md) and 
[OrRequestCondition](OrRequestCondition.md).

## Methods

### ShouldProcess
```c#
bool ShouldProcess(System.Net.Http.HttpRequestMessage requestMessage)
```
This method returns a boolean indicating if the specified *requestMessage* should be handled (true if it 
should be handled, otherwise false). This method should be thread-safe in implementations.
