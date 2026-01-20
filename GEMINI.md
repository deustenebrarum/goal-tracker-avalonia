# GoalTracker Project Context

## Overview
GoalTracker is a desktop application built with **Avalonia UI** using the **MVVM** pattern. It is designed to track financial goals and savings.

## Architecture & Technology Stack
- **Framework:** Avalonia UI (Latest version)
- **Pattern:** MVVM (Model-View-ViewModel) using `CommunityToolkit.Mvvm`.
- **Language:** C#
- **Database:** SQLite
- **ORM:** Entity Framework Core (EF Core)
- **Compatibility:** Designed to work with an existing C# Telegram bot's SQLite database.

## Functional Requirements
1.  **Goal List Page:**
    - CRUD (Create, Read, Update, Delete) operations for Goals.
    - Display a summary of **Total Savings** across all goals.
2.  **Goal Detail Page:**
    - View specific goal details.
    - Functionality to **Add** or **Remove** money from the savings.
    - **History Log:** Display a dated list of every operation (deposits/withdrawals).

## Key Entities (Inferred)
To match the "existing bot" requirement, the schema likely involves:
- **Goals Table:** Stores goal metadata and current balance.
- **Transactions/History Table:** Stores individual entries for money added or removed linked to a Goal.
