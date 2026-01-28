# Architecture Diagrams - Zimbabwe Driving School Bot

## 1. Hexagonal Architecture Overview

```
                        ┌─────────────────────────┐
                        │   WhatsApp User         │
                        │  (External System)      │
                        └────────────┬────────────┘
                                     │ Messages
                                     ▼
                    ┌────────────────────────────────┐
                    │   INBOUND ADAPTERS             │
                    │  (Ports & Adapters)            │
                    ├────────────────────────────────┤
                    │ • WhatsAppWebAdapter           │
                    │ • BotCommandHandler            │
                    │ • WhatsAppNotificationAdapter  │
                    └────────────┬───────────────────┘
                                 │ Calls
                                 ▼
           ┌─────────────────────────────────────────────┐
           │        APPLICATION LAYER                    │
           │  (Use Cases - Business Logic)               │
           ├─────────────────────────────────────────────┤
           │ • StartTestUseCase                          │
           │ • SubmitAnswerUseCase                       │
           │ • CompleteTestUseCase                       │
           │ • GetAllTestsUseCase                        │
           │ • GetTestQuestionUseCase                    │
           │ • GetUserResultsUseCase                     │
           └──────┬─────────────────────────────────┬────┘
                  │ Depends on                      │
                  ▼                                 ▼
         ┌──────────────────┐           ┌──────────────────────┐
         │   PORTS          │           │  DOMAIN LAYER        │
         │  (Interfaces)    │           │  (Core Entities)     │
         ├──────────────────┤           ├──────────────────────┤
         │ • TestRepository │           │ • Test               │
         │ • UserRepository │           │ • Question           │
         │ • ResultRepository           │ • User               │
         │ • MessagePort    │           │ • TestResult         │
         │ • NotificationPort           │                      │
         └────────┬────────┬────────────┘                      │
                  │        │                                  │
                  ▼        │                         Pure Logic│
         ┌──────────────────┴──────────────────────────────┐
         │                                                 │
         │    OUTBOUND ADAPTERS (Implementations)         │
         │                                                 │
         │    • SqliteTestRepositoryAdapter               │
         │    • SqliteUserRepositoryAdapter               │
         │    • SqliteTestResultRepositoryAdapter         │
         │                                                 │
         └────────────────────┬────────────────────────────┘
                              │
                              ▼
                    ┌──────────────────────┐
                    │   SQLite Database    │
                    │  (External Storage)  │
                    └──────────────────────┘
```

---

## 2. Data Flow - User Takes a Test

```
┌─────────────────┐
│   User sends    │
│   message "1"   │
└────────┬────────┘
         │
         ▼
┌──────────────────────────┐
│  WhatsAppWebAdapter      │
│  Receives message        │
│  Extracts userId, text   │
└────────┬─────────────────┘
         │
         ▼
┌──────────────────────────────┐
│  BotCommandHandler           │
│  Routes based on user state  │
│  Calls appropriate UseCase   │
└────────┬─────────────────────┘
         │
         ▼
┌──────────────────────────────────┐
│  StartTestUseCase                │
│  1. Get test from repository     │
│  2. Create/get user              │
│  3. Create result record         │
│  4. Update user state            │
└────────┬─────────────────────────┘
         │
         ├─────────────────────┬─────────────────┬───────────────┐
         ▼                     ▼                 ▼               ▼
   ┌─────────────┐    ┌────────────────┐  ┌─────────────┐  ┌──────────┐
   │ Test        │    │ User           │  │ TestResult  │  │ Database │
   │ Repository  │    │ Repository     │  │ Repository  │  │ (SQLite) │
   │ getTestById │    │ save()         │  │ save()      │  │          │
   └─────────────┘    └────────────────┘  └─────────────┘  └──────────┘
         │
         ▼
┌──────────────────────────────┐
│  GetTestQuestionUseCase      │
│  Load first question (Q1)    │
└────────┬─────────────────────┘
         │
         ▼
┌──────────────────────────────────┐
│  WhatsAppNotificationAdapter     │
│  Format question message         │
│  Send question to user           │
└──────────────────────────────────┘
         │
         ▼
   ┌─────────────────────────────┐
   │ User receives question      │
   │ Reads and responds with "B" │
   └─────────┬───────────────────┘
             │
             ▼
   ┌──────────────────────────────────┐
   │  SubmitAnswerUseCase             │
   │  1. Record answer in result      │
   │  2. Increment question counter   │
   │  3. Update user state            │
   └──────────┬───────────────────────┘
              │
    ┌─────────┴─────────┐
    │ More questions?   │
    └────┬──────────┬───┘
         │ YES      │ NO
         ▼          ▼
    ┌─────────┐  ┌──────────────────────┐
    │ Loop    │  │ CompleteTestUseCase  │
    │ Q2...   │  │ 1. Calculate score   │
    └─────────┘  │ 2. Save result       │
                 │ 3. Update user state │
                 └─────────┬────────────┘
                           │
                           ▼
                 ┌───────────────────────┐
                 │ Send results message  │
                 │ Score: 20/25 (80%)    │
                 │ Status: PASSED []     │
                 └──────────┬────────────┘
                            │
                            ▼
                   ┌──────────────────┐
                   │ Return to MENU   │
                   │ user.state=MENU  │
                   └──────────────────┘
```

---

## 3. Class Dependencies

```
Domain Layer:
├── Test
│   └── has many Question
├── Question
│   └── (primitive properties)
├── User
│   └── (primitive + testHistory array)
└── TestResult
    └── (primitive + answers object)

Use Cases:
├── StartTestUseCase
│   └── uses: TestRepository, UserRepository, ResultRepository
├── SubmitAnswerUseCase
│   └── uses: TestRepository, ResultRepository, UserRepository
├── CompleteTestUseCase
│   └── uses: TestRepository, ResultRepository, UserRepository
├── GetAllTestsUseCase
│   └── uses: TestRepository
├── GetTestQuestionUseCase
│   └── uses: TestRepository
└── GetUserResultsUseCase
    └── uses: ResultRepository

Ports (Interfaces):
├── TestRepositoryPort
├── UserRepositoryPort
├── TestResultRepositoryPort
├── WhatsAppMessagePort
└── NotificationPort

Adapters (Implementations):
├── SqliteTestRepositoryAdapter
│   └── implements TestRepositoryPort
├── SqliteUserRepositoryAdapter
│   └── implements UserRepositoryPort
├── SqliteTestResultRepositoryAdapter
│   └── implements TestResultRepositoryPort
├── WhatsAppWebAdapter
│   └── implements WhatsAppMessagePort
├── WhatsAppNotificationAdapter
│   └── implements NotificationPort
└── BotCommandHandler
    └── orchestrates everything
```

---

## 4. User State Machine

```
                    ┌─────────────┐
                    │    START    │
                    └──────┬──────┘
                           │
                           ▼
                    ┌─────────────┐
                    │   MENU      │
                    │ state=MENU  │
                    └──────┬──────┘
                    ┌──────┴──────────┬──────────────┐
                    │                 │              │
                  User 1            User 2         User 3
                    │                 │              │
                    ▼                 ▼              ▼
           ┌──────────────────┐ ┌──────────┐ ┌──────────────┐
           │ SELECTING_TEST   │ │MENU...   │ │MENU...       │
           │ state=SELECTING  │ └──────┬───┘ └──────┬───────┘
           └──────┬───────────┘        │            │
                  │                    ▼            ▼
                  │              ┌──────────────┐
                  │              │ Other states │
                  │              └──────────────┘
                  │
                  ▼
           ┌──────────────────┐
           │ TAKING_TEST      │
           │ state=TAKING_TEST│
           │ currentTest=1    │
           │ currentQuestion=0│
           └──────┬───────────┘
                  │
       ┌──────────┴──────────┐
       │                     │
    Answer Q1             Answer Q2
       │                     │
       ▼                     ▼
   currentQuestion++  currentQuestion++
   question 1 done    question 2 done
       │                     │
       └─────────┬───────────┘
                 │
      ┌──────────┴──────────┐
      │                     │
    Q1..Q24              Q25 (last)
      │                     │
      ▼                     ▼
   Loop Back          CompleteTest
   Next Question      Calculate Score
                      Save Result
                           │
                           ▼
                    ┌─────────────┐
                    │   MENU      │
                    │ state=MENU  │
                    │ (back)      │
                    └─────────────┘
```

---

## 5. Database Schema Relationships

```
┌──────────────────────────────────────────────┐
│ TESTS                                        │
├──────────────────────────────────────────────┤
│ test_id        (PK)                          │
│ title                                        │
│ description                                  │
│ questions      (JSON: Question[])            │
│ created_at                                   │
│ updated_at                                   │
└────────────────┬─────────────────────────────┘
                 │
                 │ has many (through JSON)
                 │
                 ▼
         ┌──────────────────────┐
         │ QUESTIONS (in JSON)  │
         ├──────────────────────┤
         │ questionId           │
         │ text                 │
         │ options (A,B,C,D)    │
         │ correctAnswer        │
         │ imageUrl (optional)  │
         └──────────────────────┘


┌──────────────────────────────────────────────┐
│ USERS                                        │
├──────────────────────────────────────────────┤
│ user_id        (PK)                          │
│ name                                         │
│ phone_number   (UNIQUE)                      │
│ test_history   (JSON: testId[])              │
│ current_test                                 │
│ current_question_index                       │
│ state          (MENU, SELECTING, TAKING)    │
│ created_at                                   │
│ updated_at                                   │
└────────────────┬─────────────────────────────┘
                 │
                 │ 1 to Many
                 │
                 ▼
┌──────────────────────────────────────────────┐
│ TEST_RESULTS                                 │
├──────────────────────────────────────────────┤
│ result_id      (PK)                          │
│ user_id        (FK → USERS)                  │
│ test_id        (FK → TESTS)                  │
│ user_name                                    │
│ answers        (JSON: {questionId: answer})  │
│ score                                        │
│ total_questions                              │
│ started_at                                   │
│ completed_at                                 │
│ created_at                                   │
└──────────────────────────────────────────────┘
```

---

## 6. Message Flow Sequence

```
Time │ WhatsApp Client      │ Handler          │ UseCase        │ Repository │ Database
─────┼──────────────────────┼──────────────────┼────────────────┼────────────┼─────────
  1  │ 'Scan QR Code'       │                  │                │            │
  2  │ (User scans)         │                  │                │            │
  3  │ ready event fired    │                  │                │            │
  4  │ 'message' event      │                  │                │            │
  5  │ message from User    │                  │                │            │
  6  │                      │ receives msg     │                │            │
  7  │                      │ creates handler  │                │            │
  8  │                      │ calls handleMsg  │                │            │
  9  │                      │                  │ execute()      │            │
 10  │                      │                  │ getUserById()  │            │
 11  │                      │                  │                │ query      │
 12  │                      │                  │                │ SELECT...  │
 13  │                      │                  │                │            │ (result)
 14  │                      │                  │ getTestById()  │            │
 15  │                      │                  │                │ query      │
 16  │                      │                  │                │ SELECT...  │
 17  │                      │                  │                │            │ (result)
 18  │                      │                  │ save(user)     │            │
 19  │                      │                  │ save(result)   │            │
 20  │                      │                  │ return success │            │
 21  │                      │ sendNotification │                │            │
 22  │ sendMessage()        │                  │                │            │
 23  │ (message goes out)   │                  │                │            │
 24  │                      │                  │                │            │
```

---

## 7. Component Interaction Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    WhatsApp Platform                             │
└──────────────────────┬──────────────────────────────────────────┘
                       │
        ┌──────────────┴──────────────┐
        │                             │
        ▼                             ▼
   ┌─────────────┐            ┌──────────────────┐
   │ QR Code     │            │ Message Events   │
   │ Display     │            │ message          │
   └─────────────┘            │ disconnected     │
                              │ error            │
                              └────────┬─────────┘
                                       │
                                       ▼
                          ┌──────────────────────────┐
                          │ WhatsAppWebAdapter       │
                          │ (Inbound Adapter)        │
                          ├──────────────────────────┤
                          │ • sendMessage()          │
                          │ • sendMediaMessage()     │
                          │ • sendButtonMessage()    │
                          │ • sendListMessage()      │
                          └──────────┬───────────────┘
                                     │
                                     ▼
                          ┌──────────────────────────┐
                          │ BotCommandHandler        │
                          │ (Message Router)         │
                          ├──────────────────────────┤
                          │ • handleMenuInput()      │
                          │ • handleTestSelection()  │
                          │ • handleTestAnswer()     │
                          │ • sendQuestion()         │
                          │ • showResults()          │
                          └────────────┬─────────────┘
                                       │
                    ┌──────────────────┼──────────────────┐
                    │                  │                  │
                    ▼                  ▼                  ▼
         ┌──────────────────┐ ┌──────────────────┐ ┌──────────────┐
         │ StartTestUseCase │ │SubmitAnswerCase  │ │CompleteTest  │
         ├──────────────────┤ ├──────────────────┤ ├──────────────┤
         │ Uses:            │ │ Uses:            │ │ Uses:        │
         │ • Test Repo      │ │ • Result Repo    │ │ • Test Repo  │
         │ • User Repo      │ │ • User Repo      │ │ • Result Repo│
         │ • Result Repo    │ │ • Test Repo      │ │ • User Repo  │
         └──────────────────┘ └──────────────────┘ └──────────────┘
                    │                  │                  │
                    └──────────────────┼──────────────────┘
                                       │
                    ┌──────────────────┴──────────────────┐
                    │                                     │
         ┌──────────▼──────────┐           ┌──────────────▼──────┐
         │ Entity Objects      │           │ WhatsAppNotification│
         ├─────────────────────┤           ├─────────────────────┤
         │ • Test              │           │ sendTestNotification│
         │ • Question          │           │ sendResultNotif.    │
         │ • User              │           │ sendQuestionNotif.  │
         │ • TestResult        │           │ sendMenuNotif.      │
         └─────────────────────┘           └─────────┬───────────┘
                                                     │
                                                     ▼
                                        ┌──────────────────────────┐
                                        │ SQLite Adapters          │
                                        ├──────────────────────────┤
                                        │ • TestRepositoryAdapter  │
                                        │ • UserRepositoryAdapter  │
                                        │ • ResultRepositoryAdapter│
                                        └──────────┬───────────────┘
                                                   │
                                                   ▼
                                        ┌──────────────────────────┐
                                        │ SQLite Database          │
                                        ├──────────────────────────┤
                                        │ • tests table            │
                                        │ • users table            │
                                        │ • test_results table     │
                                        └──────────────────────────┘
```

---

## 8. Request/Response Cycle

```
┌─────────────────────────────────────────────────────────────────┐
│ REQUEST                                                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  User sends: "1"                                               │
│     │                                                           │
│     ▼                                                           │
│  WhatsAppWebAdapter receives                                   │
│  message = { from: "123456789", body: "1" }                   │
│     │                                                           │
│     ▼                                                           │
│  BotCommandHandler.handleMessage(message)                      │
│     │                                                           │
│     ├─ Get user from repository                               │
│     ├─ Check user state (MENU)                                │
│     ├─ Parse input ("1")                                       │
│     ├─ Route to handleMenuInput()                             │
│     │                                                           │
│     ▼                                                           │
│  handleMenuInput(chatId, "1", user)                            │
│     │                                                           │
│     ├─ Set user.state = "SELECTING_TEST"                      │
│     ├─ Save user                                               │
│     ├─ Call showTestList()                                     │
│     │                                                           │
│     ▼                                                           │
│  showTestList(chatId)                                          │
│     │                                                           │
│     ├─ GetAllTestsUseCase.execute()                            │
│     │    └─ TestRepository.getAllTests()                      │
│     │       └─ Database query                                  │
│     │                                                           │
│     ├─ Format test list                                        │
│     └─ Send via WhatsAppNotificationAdapter                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ RESPONSE                                                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Message formatted:                                            │
│  "📋 Available Tests                                           │
│   1. Test 1: General Road Rules                               │
│   2. Test 2: Vehicle Maintenance                              │
│   ...                                                          │
│   Type the test number to start."                             │
│     │                                                           │
│     ▼                                                           │
│  WhatsAppWebAdapter.sendMessage(chatId, message)               │
│     │                                                           │
│     ▼                                                           │
│  WhatsApp client sends to user                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

These diagrams show the complete architecture, data flows, and interactions of the Zimbabwe Driving School WhatsApp Bot.
