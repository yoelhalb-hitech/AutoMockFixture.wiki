# What is IntegrationFixture

`IntegrationFixture` is better for integration tests where we try not to Mock objects unless obsoletely necessary, and when it does the default is to callBase.

This is an a sense closer to how AutoFixture works.

However you can easily specify when an object should by Mocked via settings (such as `AutoMockTypeControl`), methods (such as `CreateAutoMock`), and attributes.

Note however that all of these are customizable.
