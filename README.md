# PinjamJe: A Peer-to-Peer Item Borrowing App for Mahallah Residents

**Course:** INFO 4335 Mobile Application Development, Semester 1 2026/2027
**Lecturer:** Mohd Khairul Azmi Hassan
**Status:** Project proposal (Part 1)

## Table of Contents

1. [Group Members](#1-group-members)
2. [Project Title](#2-project-title)
3. [Introduction](#3-introduction)
4. [Objectives](#4-objectives)
5. [Target Users](#5-target-users)
6. [Features and Functionalities](#6-features-and-functionalities)
7. [UI Mock-up](#7-ui-mock-up)
8. [Architecture and Technical Design](#8-architecture-and-technical-design)
9. [Data Model](#9-data-model)
10. [Flowchart and Sequence Diagram](#10-flowchart-and-sequence-diagram)
11. [References](#11-references)

---

## 1. Group Members

| | Full Name | Matric No. | Role |
|---|---|---|---|
| A | Ilham Nadhirah binti Shahran | 2316542 | Accounts, profile, ratings and reminders |
| B | Shauqina Balqis binti Mat Harun | 2316818 | Item listing, photos and search |
| C | Hannah Batrisyia binti Mohd Azhar | 2317740 | Loan requests, date booking and loan history |

### Task Division

| Task | A | B | C |
|---|:---:|:---:|:---:|
| Register, login, logout and password reset | ✔ | | |
| Profile (name, mahallah, gender, photo) | ✔ | | |
| Ratings after a completed loan | ✔ | | |
| Due date reminders | ✔ | | |
| Add, edit, hide and delete items | | ✔ | |
| Item photos (camera, gallery, compression) | | ✔ | |
| Browse, search and filter | | ✔ | |
| Item details screen | | ✔ | |
| Availability calendar and sending requests | | | ✔ |
| Approve, reject and cancel, with date conflict check | | | ✔ |
| Handover, return and problem report | | | ✔ |
| Loan history and overdue display | | | ✔ |
| Shared theme, routing, testing and README | ✔ | ✔ | ✔ |

---

## 2. Project Title

**PinjamJe: A Peer-to-Peer Item Borrowing App for Mahallah Residents**

---

## 3. Introduction

### Problem Statement

Students living in a mahallah often need an item for only a few days, such as an iron, a scientific calculator, basic tools or formal wear for a presentation. Buying it is wasteful when it will be used once or twice.

The usual alternative is to ask in a WhatsApp group. This has three weaknesses:

- Requests are quickly buried under other messages.
- Nobody can see which items are available, or on which dates.
- There is no record of who borrowed an item or when it should be returned.

### Motivation

Many of these items already sit unused in nearby rooms. A simple app can connect the student who needs an item with a neighbour who has one, and give the owner enough of a record to lend with confidence.

### Relevance

The app helps students save money, reduces unnecessary purchases and encourages mutual help (*ta'awun*) within the mahallah community. Lending follows the concept of *ariyah*, the free loan of an item for use, so no fees or late penalties are charged.

---

## 4. Objectives

1. To enable a user to list an item, with a photo, in under two minutes.
2. To let users find items using at least three filters: category, mahallah and availability.
3. To prevent two approved loans of the same item on overlapping dates.
4. To record every loan from request to return, and remind the borrower one day before the due date.

---

## 5. Target Users

| Group | Description | Main needs |
|---|---|---|
| **Primary** | Students living in a mahallah, as borrowers or owners | Find items nearby, borrow for free, know when items will be returned |
| **Secondary** | Mahallah committees that lend shared equipment | Keep an organised record of loans and returns |

Every user has one account and can both lend and borrow.

---

## 6. Features and Functionalities

### Module A: Accounts, Ratings and Reminders

| Feature | Description | Main UI components |
|---|---|---|
| Register and login | Email and password sign-in, with password reset | `Form`, `TextFormField`, validators |
| Profile | Name, mahallah, gender and photo | `CircleAvatar`, `DropdownButtonFormField` |
| Ratings | Both sides give 1 to 5 stars after an item is returned | Star selector, `AlertDialog` |
| Reminders | Notification one day before the due date | `SwitchListTile`, local notification |

### Module B: Items

| Feature | Description | Main UI components |
|---|---|---|
| Manage items | Add, edit, hide or delete own items | `Form`, `FloatingActionButton` |
| Item photos | Take or choose a photo, which is compressed before saving | Image picker, `Image.memory` |
| Lending rules | Set item condition and same-gender lending | `DropdownButtonFormField`, `SwitchListTile` |
| My items | View all items listed by the user | `ListView`, `Card` |
| Browse and search | View items and search by name | `GridView`, `SearchBar` |
| Filter | Category, mahallah and availability | `FilterChip`, bottom sheet |
| Item details | Photo, condition, owner, rating and lending rules | `SingleChildScrollView`, `Card` |

### Module C: Loans

| Feature | Description | Main UI components |
|---|---|---|
| Request to borrow | Calendar with booked dates disabled, up to 14 days per loan | Calendar, `ElevatedButton` |
| Manage requests | Owner approves or rejects; borrower can cancel before handover | `TabBar`, `Card` |
| Handover and return | Owner confirms when the item is handed over and returned | Status chip, confirmation dialog |
| Problem report | Owner records a note if an item is damaged or missing | `TextFormField` |
| Loan history | Past and current loans, with overdue loans highlighted | `ListView` |

### Loan Status

| Status | Meaning | Next status |
|---|---|---|
| Requested | Borrower has sent a request | Approved, Rejected or Cancelled |
| Approved | Owner has agreed and the dates are reserved | Borrowed or Cancelled |
| Borrowed | Item is with the borrower | Returned |
| Returned | Owner has confirmed the return | Final |
| Rejected / Cancelled | Loan will not continue | Final |

*Overdue* is not a saved status. The app displays it when a borrowed item has passed its end date.

### Shariah Compliance

- Lending is free, with no fees, deposits or late penalties.
- Owners can limit an item to borrowers of the same gender.
- Users are asked to meet in public areas of the mahallah for handover.
- Prohibited or inappropriate items may not be listed.
- The app contains no advertising.

### Out of Scope

Online payment, delivery, in-app chat and live location are not included in this version.

---

## 7. UI Mock-up

![Wireframes of six PinjamJe screens](mockup.png)

| # | Screen | Purpose | Owner |
|---|---|---|---|
| 1 | Login | Sign in or go to registration | A |
| 2 | Browse | Search, filter and view items | B |
| 3 | Add Item | List an item with a photo and lending rules | B |
| 4 | Request to Borrow | Choose dates and send a request | C |
| 5 | Loans | Manage requests, handover and returns | C |
| 6 | Profile | View ratings and change reminder settings | A |

---

## 8. Architecture and Technical Design

### Layers

The app separates screens, state and data access, so that each member can work on a module with fewer conflicts.

```mermaid
flowchart TD
    UI["Screens and widgets"] --> P["Providers (ChangeNotifier)"]
    P --> R["Repositories"]
    R --> AU["Firebase Authentication"]
    R --> FS["Cloud Firestore"]
    P --> N["Notification service"]
```

### State Management: Provider

| Provider | Responsibility | Owner |
|---|---|---|
| `AuthProvider` | Signed-in user and profile | A |
| `ItemProvider` | Item list, own items, search text and filters | B |
| `LoanProvider` | Requests, approvals, loan status and booked dates | C |

`setState` is used only for temporary state inside one widget, such as showing or hiding a password. Provider was chosen because it is simple to learn and sufficient for an app of this size.

### Widget Structure

```mermaid
flowchart TD
    App["PinjamJeApp"] --> MP["MultiProvider"]
    MP --> MR["MaterialApp.router"]
    MR --> Auth["Login / Register"]
    MR --> Shell["MainShell (NavigationBar)"]
    Shell --> Browse["BrowseScreen"]
    Shell --> Mine["MyItemsScreen"]
    Shell --> Loans["LoansScreen"]
    Shell --> Profile["ProfileScreen"]
    Browse --> Card["ItemCard"]
    Browse --> Detail["ItemDetailScreen"]
    Detail --> Req["RequestScreen"]
    Mine --> Form["ItemFormScreen"]
    Loans --> LCard["LoanCard"]
```

### Navigation: go_router

| Route | Screen |
|---|---|
| `/login`, `/register` | Authentication |
| `/browse` | Browse items |
| `/items/:id` | Item details |
| `/items/:id/request` | Request to borrow |
| `/my-items` | My items |
| `/my-items/new`, `/my-items/:id/edit` | Item form |
| `/loans` | Requests and loan history |
| `/profile` | Profile and settings |

Users who are not signed in are redirected to `/login`.

### Folder Structure

```text
lib/
├── main.dart
├── app/            # theme, router
├── models/         # app_user, item, loan, rating
├── repositories/   # Firebase access
├── providers/      # auth, item, loan
├── services/       # notifications, image compression
├── screens/
│   ├── auth/
│   ├── items/
│   ├── loans/
│   └── profile/
└── widgets/        # reusable components
```

### Packages

| Package | Use |
|---|---|
| `firebase_core`, `firebase_auth`, `cloud_firestore` | Firebase services |
| `provider` | State management |
| `go_router` | Navigation |
| `image_picker` | Camera and gallery |
| `flutter_image_compress` | Reduce photo size |
| `table_calendar` | Availability calendar |
| `flutter_local_notifications` | Due date reminders |

### Firebase Services

| Service | Use |
|---|---|
| Authentication | Email and password accounts |
| Cloud Firestore | Users, items, loans and ratings, with real-time updates |

Item photos are compressed to below 300 KB and saved in Firestore, whose limit is 1 MiB per document. Each photo has its own document, so the browse list does not load full-size images. Firebase Storage can replace this later without changing the screens.

### Preventing Overlapping Loans

Each reserved day is saved as one document, using the date as its ID (for example, `2027-01-12`). When an owner approves a request, a Firestore transaction checks every requested day:

- If any day is already reserved, the approval fails and nothing is saved.
- If all days are free, the days are reserved and the loan becomes Approved together.

Reserved days are released when a loan is cancelled or returned early.

### Security Rules

- Only signed-in users can read items.
- Only the owner can edit or delete an item, or approve its requests.
- Only the borrower and owner can read a loan.
- Users can edit only their own profile.

---

## 9. Data Model

```mermaid
erDiagram
    USERS ||--o{ ITEMS : owns
    USERS ||--o{ LOANS : borrows
    ITEMS ||--o{ LOANS : "is requested in"
    ITEMS ||--o| PHOTOS : has
    ITEMS ||--o{ BOOKED_DATES : reserves
    LOANS ||--o{ BOOKED_DATES : creates
    LOANS ||--o{ RATINGS : receives

    USERS {
        string uid PK
        string name
        string email
        string gender
        string mahallah
        string avatarBase64
        boolean remindersOn
        timestamp createdAt
    }
    ITEMS {
        string itemId PK
        string ownerId FK
        string name
        string category
        string condition
        string description
        string mahallah
        string thumbnailBase64
        boolean sameGenderOnly
        boolean isListed
        timestamp createdAt
    }
    PHOTOS {
        string photoId PK
        string imageBase64
    }
    BOOKED_DATES {
        string date PK
        string loanId FK
    }
    LOANS {
        string loanId PK
        string itemId FK
        string ownerId FK
        string borrowerId FK
        timestamp startDate
        timestamp endDate
        string status
        string problemNote
        timestamp createdAt
        timestamp returnedAt
    }
    RATINGS {
        string ratingId PK
        string loanId FK
        string raterId FK
        string rateeId FK
        int stars
        string comment
    }
```

### Firestore Paths

| Path | Contents |
|---|---|
| `users/{uid}` | User profile |
| `items/{itemId}` | Item details and small thumbnail |
| `items/{itemId}/photos/{photoId}` | Full item photo |
| `items/{itemId}/bookedDates/{date}` | One document per reserved day |
| `loans/{loanId}` | Loan request and status |
| `ratings/{ratingId}` | Rating given after a loan |

---

## 10. Flowchart and Sequence Diagram

### User Flow

```mermaid
flowchart TD
    S([Open app]) --> L{Signed in?}
    L -- No --> LG[Login or register] --> B
    L -- Yes --> B[Browse items]
    B --> O{Lend or borrow?}
    O -- Lend --> AD[Add item and photo] --> LI[Item is listed]
    LI --> W[Owner receives a request]
    O -- Borrow --> D[View item details]
    D --> C[Choose dates]
    C --> SR[Send request] --> W
    W --> AP{Approve?}
    AP -- No --> RJ[Rejected] --> E([End])
    AP -- Yes --> CK{All dates free?}
    CK -- No --> ER[Show date conflict] --> W
    CK -- Yes --> OK[Approved and dates reserved]
    OK --> H[Owner confirms handover]
    H --> RM[Reminder one day before due date]
    RM --> RT[Owner confirms return]
    RT --> RA[Both sides give a rating] --> E
```

### Sequence: Request and Approval

```mermaid
sequenceDiagram
    actor B as Borrower
    participant App as PinjamJe
    participant DB as Cloud Firestore
    actor O as Owner

    B->>App: Choose dates
    App->>DB: Read booked dates
    DB-->>App: Unavailable dates
    B->>App: Send request
    App->>DB: Create loan (Requested)
    DB-->>O: Request appears in Loans
    O->>App: Tap Approve
    App->>DB: Start transaction and check dates
    alt All dates are free
        App->>DB: Reserve dates and set Approved
        DB-->>B: Status changes to Approved
    else A date is already reserved
        DB-->>App: Transaction stops
        App-->>O: Show date conflict message
    end
```

---

## 11. References

1. Flutter documentation. https://docs.flutter.dev
2. Flutter state management options. https://docs.flutter.dev/data-and-backend/state-mgmt/options
3. Firebase documentation. https://firebase.google.com/docs
4. Cloud Firestore transactions. https://firebase.google.com/docs/firestore/manage-data/transactions
5. Cloud Firestore usage and limits. https://firebase.google.com/docs/firestore/quotas
6. Material Design 3. https://m3.material.io
7. provider. https://pub.dev/packages/provider
8. go_router. https://pub.dev/packages/go_router
9. image_picker. https://pub.dev/packages/image_picker
10. flutter_image_compress. https://pub.dev/packages/flutter_image_compress
11. table_calendar. https://pub.dev/packages/table_calendar
12. flutter_local_notifications. https://pub.dev/packages/flutter_local_notifications
13. GitHub Markdown guide. https://docs.github.com/en/get-started/writing-on-github
