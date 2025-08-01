# What is AutoMockFixture? 

AutoMockFixture is based on [the AutoFixture library](https://github.com/AutoFixture/AutoFixture) but with many additions and customizations.

[AutoFixture](https://github.com/AutoFixture/AutoFixture) is a library that allows to easily create dummy objects for testing, including entire object graphs.

AutoMockFixture extends on it, by providing many features and improvements.

A core improvemnt is the support for Mocking, while AutoFixture does provide some support for Mocking (mostly for abstract objects etc.) they don't provide full support for creating general Mock objects and do not offer granular control on crucial things such as callBase.

AutoMockFixture however provides built in support for building Mock objects (using our AutoMock) and object graphs of Mock objects as well and many variants of it, and others.

Here are a list of general added features:
* Setting up `internal` properties and fields (which AutoFixture doesn't do)
* Allows building an object graph that contains circular references (which isn't allowed in AutoFixture)
* Accessing objects deep down a graph chain (for more granular setup and verification) by type and also with a simplified path syntax, even if the object doesn't naturally provide access (such as ctor arguments)
* Allows _freezing_ an outside object

Here are some of the added features on Mocking:
* Built in Mock generation and advanced control on what should be mocked (the SUT itself, the SUT properties/dependencies, all or none) and if they should callBase by default
* Setting up automatically the Mock methods, plus advanced control on how and when this happens
* Can even specify the Mock details in parameters on arguments of the test case method (so far support is limited to NUnit)
* Can setup Mock methods to return different objects for each invocation
* Provides a list of all methods that have been setup or not, and if they weren't (because of callBase or an error) it provides the reason for not setting up
* Can retrieve from the fixture all Mocks of a given type
* Can retrieve Mocks that are return values of methods to set them up, (without invoking the methods which can affect verification), by retrieving them from the fixture (either by type or by path)
* When _freeing_ objects it considers the Mocking situation and callBase details
* Verify all mocks in a fixture at once

And many more

For a full list of features see 

# What is AutoMock?

AutoMock is based on [the Moq library for mocking](https://github.com/devlooped/moq) but with many improvements on it.

Here are some of the added features:
* Simplified setup and verification (such as using `default` instead of the more verbose `It.IsAny<T>()`)
* In non callBase mode it won't call the base ctor (so you don't have to worry about ctor arguments, NOTE: This is of course a double edged sword as a ctor also does initialization for various things)
* Implicit conversion between the Mock and the concrete object
* Chain setups
* Setup verification as part of the setup process (which Moq has only limited support)
* Provide a Target object which AutoMock will automatically forward everything to when `CallBase` is true (instead of the actual base)

And others

# What is UnitFixture

`UnitFixture` is an AutoMockFixture specifically designed for the general case of a unit test which typically needs all dependencies to be mocked, while the SUT should not be mocked so it can be tested easily.

Also the default for the mocks is the not callBase, so not to be bothered with the internals of the depdencies.

Note however that all of these are customizable.

# What is IntegrationFixture

`IntegrationFixture` is better for integration tests where we try not to Mock objects unless obsoletely necessary, and when it does the default is to callBase.

This is an a sense closer to how AutoFixture works.

However you can easily specify when an object should by Mocked via settings (such as `AutoMockTypeControl`), methods (such as `CreateAutoMock`), and attributes.

Note however that all of these are customizable.

# What packages/libraries are available as part of AutoMockFixture?

## AutoMockFixture

This is the core logic of the fixture handling and is used by the other libraries that build on it.

You should typically not have to install this library directly.

## AutoMockFixture.Moq4

This is the library that provided the `AutoMock` object and all of its logic, as well as integrating it with AutoMockFixture.

If you don't use NUnit or don't need the attributes you should install this library.

## AutoMockFixture.NUnit3

This is a library that is only to add C# 11 generic attribute support on NUnit `TestCase` attributes.

This library doesn't depend on AutoMockFixture and can be installed alone, but if you install `AutoMockFixture.NUnit3.Moq4` you don't need to install this separatly

## AutoMockFixture.NUnit3.Moq4

This provides support for specifying attributes on parameters of test methods so to be able to automatically get injected.

This supports only NUnit3 currently.

Installing this library should automatically install all others (besides the `AutoMockFixture.AnalyzerAndCodeCompletion`).

## AutoMockFixture.AnalyzerAndCodeCompletion

This package is a development package providing analyzers for ensuring best practices and preventing bugs.

It also provides some support for IntelliSense for the path system strings