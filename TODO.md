# GoalTracker Task List

## Phase 1: Project Initialization & Infrastructure
- [ ] **Initialize Solution**
    - [ ] Create new Avalonia MVVM solution (`GoalTracker`).
    - [ ] Setup dependency injection.
- [ ] **Database & ORM Setup**
    - [ ] Install NuGet packages: `Microsoft.EntityFrameworkCore.Sqlite`, `CommunityToolkit.Mvvm`.
    - [ ] Define Models:
        - [ ] `Goal` (Id, Name, TargetAmount, CurrentAmount, etc.)
        - [ ] `Transaction` (Id, GoalId, Amount, Date, Type).
    - [ ] Setup `AppDbContext` for SQLite.
    - [ ] Create initial migration.

## Phase 2: Core Logic & Services
- [ ] **Services**
    - [ ] Create `IGoalService` / `GoalService`.
    - [ ] Implement "Total Savings" calculation logic.
    - [ ] Implement Add/Remove funds logic (updates Goal and writes Transaction).

## Phase 3: User Interface (MVVM)
- [ ] **Goal List View**
    - [ ] Create `GoalListViewModel`.
    - [ ] Create `GoalListView` (DataGrid or ItemsControl).
    - [ ] Display "Total Savings" summary.
    - [ ] Implement Add/Delete commands.
- [ ] **Goal Detail View**
    - [ ] Create `GoalDetailViewModel`.
    - [ ] Create `GoalDetailView`.
    - [ ] Implement Add/Remove money UI.
    - [ ] Display History list (Date, Operation).

## Phase 4: Verification
- [ ] Verify SQLite data persistence.
- [ ] Test logic for balance updates.
