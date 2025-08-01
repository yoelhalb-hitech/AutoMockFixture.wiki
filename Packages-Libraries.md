# What packages/libraries are available as part of AutoMockFixture?

## AutoMockFixture

This is the core logic of the fixture handling and is used by the other libraries that build on it.

You should typically not have to install this library directly.

## AutoMockFixture.Moq4

This is the library that provided the `AutoMock` object and all of its logic, as well as integrating it with AutoMockFixture.

If you don't use NUnit or don't need the attributes you should install this library.

## AutoMockFixture.NUnit3

This is a library to add generic method support for the NUnit `TestCase` and `TestCaseSource` so you can use a test method that is generic.

In C# 11 generic attribtues were added so you can use the `TestCase` generic version of the attributes.

This library doesn't depend on AutoMockFixture and can be installed alone, but if you install `AutoMockFixture.NUnit3.Moq4` you don't need to install this separatly

## AutoMockFixture.NUnit3.Moq4

This provides support for specifying attributes on parameters of test methods so to be able to automatically get injected.

This supports only NUnit3 currently.

Installing this library should automatically install all others (besides the `AutoMockFixture.AnalyzerAndCodeCompletion`).

## AutoMockFixture.AnalyzerAndCodeCompletion

This package is a development package providing analyzers for ensuring best practices and preventing bugs.

It also provides some support for IntelliSense for the path system strings