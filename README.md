# Namma-Santhe Ledger

## Overview

**Namma-Santhe Ledger** is a simplified digital ledger application designed for small vendors in weekly village markets, known as Santhe. It replaces traditional pocket diaries with a fast Android app that helps vendors manage customer credit transactions and track daily sales, pending dues, and payments.

**Program:** MindMatrix VTU Internship Program  
**Technology Stack:** Android, Kotlin, Jetpack Compose, Room DB  
**Domain:** Finance Management  
**Target Users:** Rural market vendors and small shopkeepers

## Problem Statement

Weekly village markets are the lifeblood of rural retail commerce in India. Small vendors often extend credit to regular customers, but many still depend on pocket diaries or memory to track dues.

Common challenges include:

- Credit management crisis: vendors struggle to track who owes what.
- Memory loss: exact dues are often forgotten during busy market days.
- Financial losses: missing credit records reduce profit.
- Poor record keeping: paper diaries are disorganized and error-prone.
- Accountability gap: vendors lack clear visibility into sales and outstanding dues.

## Solution

Namma-Santhe Ledger transforms the pocket diary into a **simplified digital khata** that enables vendors to:

- Track customer credit transactions instantly.
- Understand daily sales and pending dues.
- Record payments against outstanding balances.
- Search customer ledgers quickly.
- Send WhatsApp reminders for unpaid dues.
- Build better bookkeeping habits for sustainable micro-businesses.

## Key Features

### Quick Transaction Entry

- Select customer.
- Enter amount.
- Add Udari credit or record payment.
- Optimized for busy market environments.

### Real-Time Financial Summary

- View today's sales.
- Track total pending dues.
- See transaction and customer counts.
- Balance values update automatically after every entry.

### Customer Ledger Management

- Add customers with name and phone number.
- Search customers by name.
- View balances customer-wise.
- Track payment status through the ledger history.

### WhatsApp Reminders

- Send a WhatsApp reminder to customers with pending dues.
- Customer-specific reminder message is generated automatically.
- Works through the installed browser or WhatsApp app using a `wa.me` link.

## Scope Of Application

### Included

| Category | Details |
| --- | --- |
| Target users | Small vendors in weekly village markets |
| Primary function | Digital credit and transaction ledger |
| Geographic scope | Rural markets across India |
| Transaction speed | Fast credit/payment entry |
| User base | Non-technical merchants and small businessmen |
| Key operations | Customer management, credit entry, payment logging |
| Data storage | Local device database using Room DB |
| Language support | English UI foundation, ready for regional language expansion |

### Excluded From MVP

- Online payment gateway integration.
- Inventory management.
- Multi-vendor marketplace features.
- Advanced financial analytics.
- POS system functionality.

## MVP Features Implemented

- Daily summary dashboard.
- Customer creation and deletion.
- Customer search.
- Quick credit and payment entry.
- Automatic timestamping for transactions.
- Local Room database persistence.
- Pending dues calculation.
- Customer-wise balance overview.
- Ledger/history screen.
- WhatsApp reminder launcher.
- Nature-friendly green and earth-tone Material UI.

## Good-To-Have Future Enhancements

- Batch customer import.
- Batch payment recording.
- Weekly and monthly sales trends.
- Top customers by credit amount.
- Payment collection trends.
- Kannada, Marathi, and Tamil localization.
- Cloud backup and restore.
- Digital receipt generation.
- Expense tracking.
- PIN or biometric lock.
- SQLCipher local database encryption.
- Reminder history and scheduled follow-ups.

## Technical Architecture

| Component | Technology |
| --- | --- |
| Platform | Android Native |
| Language | Kotlin |
| UI framework | Jetpack Compose, Material Design |
| Architecture | MVVM-inspired ViewModel and Repository pattern |
| Database | Room DB over SQLite |
| Notifications/reminders | WhatsApp intent/link integration |
| Build system | Gradle Kotlin DSL |

## System Architecture

```text
Android Application
|
+-- Presentation Layer
|   +-- Home Screen
|   +-- Customer Management
|   +-- Quick Transaction Entry
|   +-- Ledger History
|
+-- Business Logic Layer
|   +-- LedgerViewModel
|   +-- Balance Calculation
|   +-- Transaction Validation
|   +-- Summary Generation
|
+-- Data Layer
|   +-- Room Database
|   +-- Customer DAO
|   +-- Transaction DAO
|   +-- Ledger Repository
|
+-- External Services
    +-- WhatsApp reminder link
```

## Functional Requirements

### FR1: Customer Management

- Add a new customer with name and contact.
- Delete a customer and related transactions.
- Search customer by name.
- Display customer list with balance overview.

### FR2: Transaction Recording

- Select customer from dropdown.
- Enter transaction amount.
- Specify transaction type: Credit or Payment.
- Auto-timestamp all entries.
- Support decimal amounts.

### FR3: Balance Calculation

- Calculate net balance in real time.
- Update balance on every transaction.
- Display total pending dues.
- Show customer-wise outstanding amount.

### FR4: Daily Summary

- Total sales for the day.
- Total pending dues.
- Number of transactions.
- Number of customers.

### FR5: Ledger Search

- Search by customer name.
- Display transaction history.
- Show transaction date, amount, type, and note.

### FR6: Reminders

- Launch WhatsApp reminder message.
- Generate customer-specific due message.
- Allow manual reminder trigger from pending dues/customer list.

### FR7: Data Persistence

- Store customers locally.
- Store transactions locally.
- Keep data after app restart.
- Use Room DB for structured storage.

## Non-Functional Requirements

### Performance

| Requirement | Specification |
| --- | --- |
| Transaction entry speed | Complete entry quickly during market use |
| Search response time | Customer search should feel instant |
| Balance calculation | Real-time update after every entry |
| App launch time | Should open quickly on budget Android phones |

### Reliability

| Requirement | Specification |
| --- | --- |
| Offline operation | Core ledger works without internet |
| Data integrity | Transactions stored in local database |
| Error recovery | Invalid amount entries are ignored safely |

### Usability

| Requirement | Specification |
| --- | --- |
| UI design | Nature-friendly colors |
| Learning curve | Simple enough for first transaction in minutes |
| Navigation | Home, Customers, and Ledger tabs |
| Font size | Readable Material typography |

### Security And Privacy

| Requirement | Specification |
| --- | --- |
| Local storage | Data remains on device |
| Cloud transmission | No cloud sync in MVP |
| Future security | PIN, biometric lock, and SQLCipher can be added |

### Scalability

| Requirement | Specification |
| --- | --- |
| Customer database | Designed for hundreds of customers |
| Transaction volume | Room DB supports large local ledgers |
| Storage | Lightweight SQLite database |

### Accessibility

| Requirement | Specification |
| --- | --- |
| Text scaling | Compose follows Android text scaling |
| Color contrast | Material color system with clear primary/error states |
| Regional languages | Structure can be localized through string resources |

## User Persona

**Small Santhe Vendor**

- Age: 25-55 years.
- Education: basic to secondary.
- Tech literacy: low to medium.
- Income: daily market earnings.
- Device: budget Android phone.

Goals:

- Track customer credit quickly.
- Know daily sales.
- Collect outstanding payments.
- Manage multiple regular customers.

## User Journey

### Transaction Entry Flow

```text
Start app
  |
  v
Home screen shows summary
  |
  v
Select customer
  |
  v
Enter amount
  |
  v
Choose Udari or Payment
  |
  v
Save transaction
  |
  v
Home screen updates balance
```

### Customer Search Flow

```text
Open Customers tab
  |
  v
Type customer name
  |
  v
View matching customers
  |
  v
Check balance
  |
  v
Send reminder or record transaction
```

## Key Screens

1. **Home Screen**
   - Daily summary dashboard.
   - Quick transaction entry.
   - Pending dues list.

2. **Customer Management**
   - Add customer form.
   - Customer search.
   - Balance overview.
   - Delete option.

3. **Ledger/History**
   - All transaction list.
   - Customer filter chips.
   - Transaction type, date, amount, and note.

4. **Reminder Action**
   - WhatsApp reminder button for customers with pending dues.

## Success Criteria

- Total pending dues visible on home screen.
- Daily sales figure visible.
- Customer ledger searchable by name.
- Transaction history sorted by timestamp.
- Credit and payment entries update balances immediately.
- App data persists after closing and reopening.
- Core features work without internet.
- WhatsApp reminder opens only when user taps the reminder action.

## Impact Goals

### Financial Inclusion

Introduce systematic digital bookkeeping to small vendors in the unorganized retail sector.

### Micro-Business Stability

Reduce bad debts and improve payment collection for micro-entrepreneurs.

### Digital India Alignment

Move Santhe bookkeeping from paper diaries to a simple digital system.

### Empowerment Through Technology

Help non-technical vendors use mobile technology for better business management.

## Installation And Setup

### Prerequisites

- Android Studio.
- Android SDK installed.
- JDK bundled with Android Studio.
- Android phone or emulator.

### Open In Android Studio

1. Open Android Studio.
2. Choose **Open**.
3. Select `C:\Users\deiva\AndroidStudioProjects\NammaSantheLedger`.
4. Let Gradle sync finish.
5. Select the `app` run configuration.
6. Run on an emulator or connected Android phone.

## Build APK

```bash
./gradlew assembleDebug
```

Generated APK:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Testing

### Build Verification

```bash
./gradlew :app:assembleDebug
```

### Manual Testing Scenarios

1. Add a customer.
2. Add an Udari credit entry.
3. Record a payment for the same customer.
4. Verify pending balance updates.
5. Search customer by name.
6. Open the Ledger tab and verify transaction history.
7. Tap WhatsApp reminder for a customer with pending dues.
8. Close and reopen the app and verify data is still present.

## App Structure

```text
NammaSantheLedger/
+-- app/
|   +-- src/main/
|   |   +-- java/com/nammasanthe/ledger/
|   |   |   +-- MainActivity.kt
|   |   |   +-- NammaSantheLedgerApp.kt
|   |   |   +-- data/
|   |   |   |   +-- AppDatabase.kt
|   |   |   |   +-- Customer.kt
|   |   |   |   +-- CustomerDao.kt
|   |   |   |   +-- LedgerRepository.kt
|   |   |   |   +-- LedgerTransaction.kt
|   |   |   |   +-- TransactionDao.kt
|   |   |   +-- ui/
|   |   |       +-- LedgerViewModel.kt
|   |   |       +-- theme/Theme.kt
|   |   +-- res/
|   |   +-- AndroidManifest.xml
|   +-- build.gradle.kts
+-- gradle/
+-- build.gradle.kts
+-- settings.gradle.kts
+-- README.md
```

## Development Guidelines

- Follow Google's Android Kotlin style guide.
- Keep UI simple for non-technical users.
- Prefer Compose components and Material Design.
- Use meaningful names for models, DAOs, and ViewModels.
- Keep business logic in repository/ViewModel layers.
- Keep database operations in Room DAOs.

## API Documentation

### Customer Entity

```kotlin
@Entity(tableName = "customers")
data class Customer(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val name: String,
    val phone: String,
    val createdAt: Long = System.currentTimeMillis()
)
```

### Transaction Entity

```kotlin
@Entity(tableName = "transactions")
data class LedgerTransaction(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val customerId: Long,
    val amount: Double,
    val type: TransactionType,
    val note: String = "",
    val createdAt: Long = System.currentTimeMillis()
)
```

### ViewModel

```kotlin
class LedgerViewModel(private val repository: LedgerRepository) : ViewModel()
```

The ViewModel exposes a `LedgerUiState` containing summary, customer balances, and transactions.

## Project Status

**Current Phase:** MVP Development  
**Version:** 0.1.0  
**Last Updated:** May 2026

## Additional Resources

- [Android Developer Documentation](https://developer.android.com/)
- [Room Database Guide](https://developer.android.com/training/data-storage/room)
- [ViewModel Architecture](https://developer.android.com/topic/libraries/architecture/viewmodel)
- [Material Design](https://material.io/design)

## Deployment Checklist

- [ ] Debug APK builds successfully.
- [ ] App installs on device.
- [ ] Customer creation tested.
- [ ] Credit entry tested.
- [ ] Payment entry tested.
- [ ] Ledger history tested.
- [ ] WhatsApp reminder tested.
- [ ] Data persistence tested.
- [ ] Release APK signed.
- [ ] User manual prepared.

## License

This project is part of the MindMatrix VTU Internship Program.

## Support

For issues, questions, or feedback, use the project repository issue tracker or contact the project lead.

Built for rural financial inclusion.
