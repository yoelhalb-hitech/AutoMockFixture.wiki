# What is UnitFixture

`UnitFixture` is an AutoMockFixture specifically designed for the general case of a unit test which typically needs all dependencies to be mocked, while the SUT should not be mocked so it can be tested easily.

Also the default for the mocks is the not callBase, so not to be bothered with the internals of the depdencies.

Note however that all of these are customizable.