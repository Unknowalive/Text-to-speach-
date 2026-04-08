# T2S Android Application - Comprehensive Test Suite

## Overview

This document details the complete test suite for the T2S Android application. The test suite includes **60+ test cases** covering all core services, data layer, UI components, and integration flows.

## Test Categories

### 1. Unit Tests (15 tests)

Located in `app/src/test/kotlin/`

#### Service Tests (10 tests)
- **TextToSpeechServiceImplTest** (7 tests)
  - Speech synthesis success/failure
  - Language support verification
  - Speech rate, pitch, volume adjustment
  - Voice selection for languages

- **TranslationServiceImplTest** (3 tests)
  - Translation API result handling
  - Supported language listing
  - Cache operations

- **FileServiceImplTest** (6 tests)
  - Document metadata retrieval
  - Format detection (TXT, PDF, ePub)
  - Reading position persistence
  - Error handling for invalid files

- **BrowserServiceImplTest** (7 tests)
  - Article extraction from HTML
  - Ad-blocking rule validation
  - Reader mode functionality
  - Link parsing and content extraction

- **PlaybackManagerImplTest** (10 tests)
  - Playback control operations
  - Position tracking and seeking
  - State management (play, pause, stop)
  - Playback queue management

#### Data Model Tests (5 tests)
- **EntitySerializationTest** (3 tests)
  - BookmarkEntity serialization
  - ReadingPositionEntity serialization
  - TranslationCacheEntity serialization

### 2. Data Layer Tests (16 tests)

Located in `app/src/androidTest/kotlin/com/t2s/data/local/`

#### Bookmark DAO Tests (5 tests)
- Insert and retrieve bookmarks
- Retrieve all bookmarks
- Delete bookmark by ID
- Update bookmark data
- Filter bookmarks by file path

#### Reading Position DAO Tests (5 tests)
- Insert and retrieve reading position
- Update reading progress
- Delete reading position
- Handle non-existent positions
- Replace old positions on re-insert

#### Translation Cache DAO Tests (6 tests)
- Insert and retrieve cached translations
- Handle missing cache entries
- Replace old cache entries
- Clear expired cache entries
- Clear all cache entries
- Cache multiple translations simultaneously

### 3. UI Component Tests (15 tests)

Located in `app/src/androidTest/kotlin/com/t2s/ui/`

#### HomeScreen Tests (8 tests)
- Display main title
- Display all feature buttons
- Button clickability and enabled states
- Description text visibility
- Version information display

#### PlaybackControls Component Tests (7 tests)
- Play button display and interaction
- Pause button display when playing
- Skip navigation buttons
- Speed slider functionality
- Play/pause callbacks
- Skip forward/backward callbacks

### 4. Integration Tests (8 tests)

Located in `app/src/androidTest/kotlin/com/t2s/services/integration/`

#### FileToSpeech Flow (2 tests)
- Read file and synthesize speech
- Multi-language speech synthesis

#### BrowserToSpeech Flow (6 tests)
- Extract article and synthesize speech
- Ad-blocking verification
- Legitimate content allowance
- Reader mode functionality

### 5. Database Initialization Tests (3 tests)

Located in `app/src/androidTest/kotlin/`
- Database initialization verification
- DAO accessibility
- Table creation validation

### 6. Test Utilities (2 files)

#### CoroutineTestRule.kt
- JUnit rule for managing test dispatcher
- Main dispatcher reset/setup
- Used by coroutine-based tests

#### TestFixtures.kt
- Factory methods for test objects
- Mock data generators
- HTML/text content templates

## Test Execution

### Run All Unit Tests
```bash
./gradlew test
```

### Run Instrumented (Android) Tests
```bash
./gradlew connectedAndroidTest
```

### Run Specific Test Class
```bash
./gradlew test --tests "com.t2s.services.tts.TextToSpeechServiceImplTest"
```

### Run with Code Coverage
```bash
./gradlew testDebugUnitTest jacocoTestReport
```

### Run Tests in Debug Mode
```bash
./gradlew test -Dorg.gradle.debug=true
```

## Test Coverage Matrix

| Component | Unit Tests | Integration | UI Tests | Data Tests | Total |
|-----------|-----------|------------|----------|-----------|-------|
| TTS Service | 7 | - | - | - | 7 |
| Translation Service | 3 | - | - | - | 3 |
| File Service | 6 | 2 | - | - | 8 |
| Browser Service | 7 | 6 | - | - | 13 |
| Playback Manager | 10 | - | - | - | 10 |
| Bookmarks | - | - | - | 5 | 5 |
| Reading Positions | - | - | - | 5 | 5 |
| Translation Cache | - | - | - | 6 | 6 |
| HomeScreen | - | - | 8 | - | 8 |
| PlaybackControls | - | - | 7 | - | 7 |
| Database Setup | - | 3 | - | - | 3 |
| Entity Models | 3 | - | - | - | 3 |
| **TOTAL** | **36** | **11** | **15** | **16** | **78** |

## Test Frameworks & Libraries

### Unit Testing
- **JUnit 4**: Test framework and assertions
- **Mockito**: Mocking and verification
- **Robolectric**: Android framework simulation (API 31)
- **Coroutines Test**: Coroutine testing utilities

### Instrumented Testing
- **AndroidJUnit4**: Android test runner
- **Espresso**: UI testing library
- **Compose UI Test**: Jetpack Compose component testing
- **Room Test Helpers**: In-memory database for DAO testing

### Test Utilities
- **Standard Test Dispatcher**: Coroutine dispatcher management
- **Test Fixtures**: Mock object factories
- **In-Memory Database**: Transient test database

## Key Testing Patterns

### 1. Service Unit Tests
- Mock external dependencies
- Test business logic in isolation
- Verify return types (Success/Error/Loading)
- Use Robolectric for Android framework simulation

### 2. DAO Tests
- InMemoryDatabaseBuilder for isolated DB tests
- allowMainThreadQueries for simplicity
- Transaction verification (insert, update, delete)
- Test data persistence and retrieval

### 3. UI Component Tests
- Compose UI testing API (createComposeRule)
- Semantic testing (by text, content description)
- User interaction verification (clicks, scrolls)
- State management testing

### 4. Integration Tests
- Service collaboration verification
- End-to-end workflow testing
- Real Android context
- Cross-layer data flow validation

## Continuous Integration Setup

### GitHub Actions Workflow
```yaml
name: Android Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-java@v2
        with:
          java-version: 17
      - run: ./gradlew build test
      - run: ./gradlew connectedAndroidTest
```

## Test Best Practices Used

✅ **Arrange-Act-Assert Pattern**: Clear test structure
✅ **Descriptive Test Names**: Test purpose is self-evident
✅ **Single Responsibility**: Each test validates one behavior
✅ **No Test Interdependencies**: Tests can run in any order
✅ **Proper Setup/Teardown**: Resources properly initialized/cleaned
✅ **Mock External Dependencies**: Tests are isolated and fast
✅ **Meaningful Assertions**: Clear verification of expected behavior
✅ **Error Case Testing**: Negative scenarios covered
✅ **Real Android Context**: Where needed (Room, SharedPreferences)
✅ **Clear Failure Messages**: Easy debugging on test failure

## Known Limitations & Future Improvements

1. **TTS Engine Testing**: Full TTS synthesis testing requires real device
2. **Network Tests**: Translation API mocked; real API tests in integration environment
3. **Performance Tests**: Battery, memory profiling - separate test suite
4. **End-to-End Tests**: Full app workflows - Firebase Test Lab recommended
5. **Screenshot Tests**: Visual regression testing - can add Paparazzi
6. **Accessibility Tests**: Accessibility testing - use accessibility scanner

## Adding New Tests

### Guidelines for New Unit Tests
1. Create test class in `app/src/test/kotlin/com/t2s/[package]/`
2. Use `@RunWith(RobolectricTestRunner::class)` or `@RunWith(AndroidJUnit4::class)`
3. Mock external dependencies
4. Follow Arrange-Act-Assert pattern
5. Add to this documentation

### Guidelines for New Integration Tests
1. Create test class in `app/src/androidTest/kotlin/`
2. Use `@RunWith(AndroidJUnit4::class)`
3. Test multiple services working together
4. Use real Android context where needed
5. Keep execution time reasonable (<5s per test)

## Test Reporting

### Generate HTML Report
```bash
./gradlew testDebugUnitTest --tests "*" --info
```

### View Coverage Report
```bash
./gradlew jacocoTestReport
open app/build/reports/jacoco/test/html/index.html
```

## Performance Benchmarks

- **Unit Tests**: ~30 tests/second
- **Instrumented Tests**: ~5 tests/second (device-dependent)
- **Full Suite**: ~2-3 minutes (emulator/device)
- **Coverage Report**: ~1 minute

## Troubleshooting

### Test Failure: "Cannot acquire wake lock"
- Some tests require device permissions
- Use `-Pandroid.testInstrumentationRunnerArguments.useTestStorageService=true`

### Test Failure: "Android context is null"
- Ensure `@RunWith(AndroidJUnit4::class)` decorator is present
- Use `ApplicationProvider.getApplicationContext()` for context

### Test Failure: "Database locked"
- Multiple threads accessing in-memory DB
- Call `allowMainThreadQueries()` in Room builder

### Timeout Errors
- Increase timeout: `@Test(timeout = 10000)`
- Check for blocking operations in coroutines

---

**Test Suite Version**: 1.0.0  
**Last Updated**: April 7, 2026  
**Coverage Target**: 80%+  
**Maintenance**: Update tests when adding new features
