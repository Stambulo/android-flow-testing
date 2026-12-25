
# Android Flow Testing

[![Android CI](https://github.com/Stambulo/android-flow-testing/actions/workflows/android-ci.yml/badge.svg)](https://github.com/Stambulo/android-flow-testing/actions/workflows/android-ci.yml)

Practical examples of testing Kotlin coroutines and StateFlow in Android ViewModels using Turbine, kotlinx-coroutines-test, and Mockito.

## Overview

This project demonstrates how to verify asynchronous ViewModel behavior, observe state transitions, and test multiple concurrent StateFlow streams in isolation.

## Test Scenarios

| Scenario | Description |
|---|---|
| Initial state | Verify the ViewModel starts in the Waiting state |
| Single StateFlow | Verify state transitions during a computation |
| Multiple StateFlows | Observe and verify two independent state streams during concurrent computations |

Expected state lifecycle:

```text
Waiting → Running → Finished → Waiting
```

## Architecture

The project contains two independent ViewModel examples.

- `SingleFlowViewModel` — executes a computation and exposes its state through StateFlow.
- `MultiFlowViewModel` — runs two concurrent computations using async and awaitAll.
- `HeavyComputationTemplate` — a suspendable dependency that can be mocked during testing.

## Technology Stack

- Kotlin 1.9.0
- Android SDK 34
- Jetpack Compose
- Kotlin Coroutines and StateFlow
- Hilt 2.48
- JUnit 4
- Turbine 1.0.0
- kotlinx-coroutines-test 1.7.1
- Mockito 5.3.1

## Testing Techniques

- Testing StateFlow emissions with `awaitItem()`.
- Observing multiple flows using `turbineScope` and `testIn()`.
- Replacing the Main dispatcher with `StandardTestDispatcher`.
- Mocking suspend functions.
- Using `runTest` for coroutine-based unit tests.

## Getting Started

### Prerequisites

- Android Studio
- JDK 17
- Android SDK 34

Open the project in Android Studio and synchronize Gradle.

Run the unit tests on Linux or macOS:

```bash
./gradlew testDebugUnitTest
```

On Windows:

```powershell
.\gradlew.bat testDebugUnitTest
```

## Project Status

This is an educational Android testing project.

Planned improvements:

- Cancellation and exception handling tests
- SharedFlow and cold Flow examples
- Virtual time and timeout testing
- StateFlow conflation scenarios
- Dependency updates
- Automated testing with GitHub Actions

## Author

[Anatolie Stambulo](https://github.com/Stambulo)
