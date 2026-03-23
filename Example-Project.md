# Example Project

The [`Example.Api`](https://github.com/lemonlion/TestTrackingDiagrams/tree/main/Example.Api) folder contains a complete working example:

- **`src/Example.Api`** — A simple dessert provider API with `CakeController`, `EggsController`, `FlourController`, `MilkController`
- **`fakes/`** — In-memory HTTP fakes for downstream dependencies (Cow Service)
- **`tests/`** — Test projects demonstrating every supported framework:
  - `Example.Api.Tests.Component.XUnit` — Plain xUnit
  - `Example.Api.Tests.Component.BDDfy.xUnit3` — BDDfy + xUnit v3
  - `Example.Api.Tests.Component.ReqNRoll.xUnit2` — ReqNRoll + xUnit v2
  - `Example.Api.Tests.Component.ReqNRoll.xUnit3` — ReqNRoll + xUnit v3
  - `Example.Api.Tests.Component.LightBDD.xUnit2` — LightBDD + xUnit v2
  - `Example.Api.Tests.Component.NUnit4` — NUnit

**To run the examples:**

```bash
cd Example.Api
dotnet test
```

Then browse to `tests\<project>\bin\Debug\net8.0\Reports\` to view the generated reports.

> **Note:** For the BDDfy integration, diagrams are also injected into the standard BDDfy-produced HTML report (`BDDfy.html`), in addition to the TestTrackingDiagrams reports.
