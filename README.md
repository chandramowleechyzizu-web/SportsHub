# SportsHub

A Windows Forms (C# / .NET Framework 4.8) multi-vendor sports marketplace.
Customers browse products from many shops, place orders and write reviews;
shop owners manage products, discounts and deliveries; a Super Admin approves
shops, manages categories and monitors commissions.

Database: SQL Server Express (`SportsHubDB`), schema in `Data\01_SportsHubDB_Setup.sql`.
Entity-relationship diagram: `SportsHub_ERD.drawio` (10 tables).
Viva mapping (feature -> file/method/SQL): `VIVA_PREP.md`.

## Tech stack

- C# 7.x, .NET Framework 4.8, WinForms (`System.Windows.Forms`, GDI+ charts)
- `System.Data.SqlClient` with parameterized ADO.NET queries and `SqlTransaction`
- Guna.UI2 (`Guna.UI2.WinForms` 2.0.5.1) for styled admin buttons
- SQL Server Express: tables, FKs, CHECK/UNIQUE constraints, persisted computed columns

## Demo accounts (seeded by both SQL scripts)

| Role | Email | Password | Notes |
|---|---|---|---|
| Admin | `admin@sportshub.demo` | `Admin@123` | Super Admin console |
| Shop Owner | `owner@sportshub.demo` | `Owner@123` | Owns two approved shops: "Dhaka Sports Arena" and "Sylhet Sports Corner" (switch with the Shop dropdown, or add more with the **+ Shop** button) |
| Shop Owner (pending) | `pending@sportshub.demo` | `Owner@123` | Owns **pending** shop "Riverside Sports" — invisible to customers until Admin approves it (good for demonstrating the approval flow) |
| Customer | `customer@sportshub.demo` | `Customer@123` | Has a completed demo order + review |

`Data\01_SportsHubDB_Setup.sql` also creates two extra sample customers
(`rahim@example.com`, `karim@example.com`) whose passwords are not part of the demo credentials above.
`Data\02_DemoSeedData.sql` is idempotent — running it again adds nothing twice.

## Setup from scratch

### 1. Configure the SQL Server connection

The connection string in `App.config` points to a specific local machine:

```xml
Data Source=DESKTOP-E31956Q\SQLEXPRESS;Initial Catalog=SportsHubDB;User Id=sportshub;Password=SportsHub@123;TrustServerCertificate=True;
```

**Change `DESKTOP-E31956Q\SQLEXPRESS` to your own SQL Server Express instance**
(e.g. `.\SQLEXPRESS` or `localhost\SQLEXPRESS`) before running the app on another PC.

The app uses the dedicated SQL login `sportshub` (`db_owner` on `SportsHubDB`)
instead of Integrated Security. Reason: when Visual Studio is run as Administrator,
the elevated AzureAD Windows token cannot be matched to a SQL login and every query
fails with *"Login failed for user 'AzureAD\...'"*. SQL auth avoids that entirely.

- SQL Server must be in **Mixed Mode** (`LoginMode = 2`) for SQL logins to work;
  restart `MSSQL$SQLEXPRESS` after changing the authentication mode.
- Create the login once (adjust the password if you want):

```sql
CREATE LOGIN [sportshub] WITH PASSWORD = N'SportsHub@123';
GO
-- after running 01_SportsHubDB_Setup.sql:
USE [SportsHubDB];
GO
CREATE USER [sportshub] FOR LOGIN [sportshub];
ALTER ROLE [db_owner] ADD MEMBER [sportshub];
GO
```

- Override just the password without recompiling: set the environment variable
  `SPORTSHUB_DB_PASSWORD` before launching the app
  (see `Data\DatabaseConnection.GetConnection`). Server, database and user still
  come from `App.config`.

### 2. Create the database and demo data

1. Run `Data\01_SportsHubDB_Setup.sql` in SSMS / sqlcmd. It creates `SportsHubDB`,
   all 10 tables, computed columns, the 5 default categories, and a complete demo
   dataset (accounts, shops, products, one active offer, cart items, one completed
   order with review) followed by runnable JOIN / GROUP BY / HAVING / AVG examples.
   **It drops an existing `SportsHubDB` first** — see Troubleshooting.
2. Run `Data\02_DemoSeedData.sql` (safe to re-run). Every insert is guarded by
   `NOT EXISTS` / `IF NOT EXISTS`, so it only fills in missing demo rows — useful
   if you want demo data after creating your own first admin.

### 3. Build and run

Open `SportsHub.slnx` in Visual Studio (or build with MSBuild) and Run.
On a fresh database with **no** admin account, `Program.Main` opens
`AdminSetupForm` automatically; once an admin exists, you land on `LoginForm`.

## Suggested demo flow

1. Login as `pending@...` (Shop Owner) -> add/edit products (they are *not*
   visible in the storefront yet because the shop is pending approval).
2. Login as Admin -> **Shops Approval** tab -> select "Riverside Sports" -> **Approve**.
3. Login as Shop Owner (`owner@...`) -> add a product, activate a discount offer,
   lower stock to trigger the **LOW STOCK ALERT** banner on the Stock tab.
4. Login as Customer -> search/filter/sort (incl. *Discount only*, autocomplete,
   ratings; click a product **image** for its details popup) -> select product ->
   **Add Selected to Cart**. The **Recommended** tab suggests products from
   categories the customer already bought, then top deals/top-rated.
   (adjust quantity with `+`/`-`, or **Remove**) -> choose **Delivery**
   (HomeDelivery + address, or free Pickup) -> **Checkout** -> **Print Invoice**
   previews/prints the last order's invoice.
5. Customer opens **My Orders** (delivery status per shop) and **My Reviews**
   (only purchased products can be reviewed).
6. Shop Owner opens **Orders** -> updates delivery status (Delivered/PickedUp
   mark the order Completed) -> check **Earnings Report** (with monthly bar chart),
   **Offers** and **Customer Reviews**.
7. Admin opens **Platform Commission** (10% commission per shop order),
   **Top Products** and **Low-Rated Shops**.

## Features by role

| Role | Dashboard | Features |
|---|---|---|
| Super Admin | `AdminDashboardForm` | Shop approve/reject, suspend/activate, commission & top-product reports, low-rated shop alerts (`HAVING AVG(Rating) < 2.5`), category CRUD (soft delete), review moderation |
| Shop Owner | `ShopOwnerDashboardForm` | Multi-shop switcher + create shop, product CRUD (soft delete), order status updates with parent-order sync, low-stock alerts, earnings/commission totals + GDI+ monthly chart, discount offers, customer reviews |
| Customer | `CustomerHomeForm` | Browse/search/filter/sort, active discounts, autocomplete, category thumbnails + details popup, cart + quantity controls, transactional checkout + printable invoice, My Orders, purchased-only reviews, recommendations |

## Verified feature checklist (against the running code)

| Delivered feature | Evidence in code |
|---|---|
| Sign In / Sign Up | `LoginForm`, `SignUpForm` (customer + owner + pending shop in one transaction), `AdminSetupForm`, `PasswordHelper` (PBKDF2) |
| Multiple user types | `User` -> `AdminUser` / `ShopOwnerUser` / `CustomerUser`, polymorphic `CreateDashboard()`, `IsActive` and shop-approval checks |
| Buy specific products | Storefront -> Cart -> transactional Checkout -> `Orders` / `ShopOrders` / `OrderItems` |
| Delivery / order status tracking | `DeliveryMethod` (HomeDelivery / Pickup), `ShopOrders.DeliveryStatus` updates with parent `Orders.OrderStatus` sync, visible in **My Orders** |
| Search / multi-criteria filtering | `txtSearch` (+ autocomplete), `cmbCategory`, `cmbMinPrice`, `cmbMaxPrice`, `cmbSort`, `chkDiscountOnly` |
| Reviews & moderation | `btnSubmitReview_Click` (purchased products only), Admin `btnDeleteReview_Click`, `btnSuspend_Click` / `btnReject_Click` |

Not implemented (demo scope): payment gateway / dummy Visa-bKash redirect, Admin user-management or payment-dispute screen, Admin stock screen, Admin monthly/weekly sales or product-discount screen. Stock alerts, the monthly earnings chart and discount offers are Shop-Owner features.

## Database design

10 tables: `Users`, `Shops`, `Categories`, `Products`, `CartItems`, `Orders`,
`ShopOrders`, `OrderItems`, `Offers`, `Reviews`.

- One `Orders` row can span multiple shops via `ShopOrders` (per-shop split,
  delivery status, 10% `CommissionRate`, persisted computed `CommissionAmount`
  and `ShopEarning`).
- `OrderItems.LineTotal` is a persisted computed column: `(Quantity * UnitPrice) - DiscountAmount`.
- Discounts come from the highest active `Offers` row per product within its
  `StartDate`/`EndDate` window (`OfferService.GetLineDiscount`); the per-unit
  discount is rounded to 2 decimals before multiplying by quantity.
- Soft deletes (`IsActive = 0`) preserve order history and avoid breaking FKs.

## Project structure

```
SportsHub/
  Program.cs               Entry point: first-run admin setup -> LoginForm,
                           global exception handlers (no silent crashes)
  App.config               Connection string "SportsHubConnection"
  Data/
    DatabaseConnection.cs  Single place that builds SqlConnections
    UserRepository.cs      Login (PBKDF2 verify) + role-object factory
    ShopRepository.cs      Admin shop list + approve/reject
    01_SportsHubDB_Setup.sql  Fresh-database schema, categories, demo data & demo queries
    02_DemoSeedData.sql       Idempotent demo seeder
  Services/
    AdminService.cs        First-run Super Admin detection/creation
  Models/                  User base class + Admin/ShopOwner/Customer
                           (polymorphism: Login -> CreateDashboard())
  Helpers/
    PasswordHelper.cs      PBKDF2 hashing (v2 = SHA256, legacy fallback)
    OfferService.cs        Active discount lookup for cart/checkout
    Session.cs             Current logged-in user (static)
    UiTheme.cs             Shared colours + friendly grid headers
    UiMessages.cs          Consistent Info/Warning/Error/Confirm dialogs
  Forms/
    Auth/                  LoginForm, SignUpForm (shop created atomically)
    Customer/              CustomerHomeForm (storefront, cart, checkout,
                           invoice, My Orders, My Reviews, Recommended)
    ShopOwner/             ShopOwnerDashboardForm (Products CRUD, Orders,
                           Stock alerts, Earnings + chart, Offers, Reviews)
    SuperAdmin/            AdminDashboardForm (approvals, commission,
                           categories, review moderation), AdminSetupForm
```

Product thumbnails live in `Assets\` (`cricket.png`, `football.png`,
`badminton.png`, `fitness.png`, `sportswear.png`) and are copied next to the
exe at build time; replacing a file with a real product photo of the same
name changes the grid + details-popup image with no code change.

Design notes worth knowing:

- Every dashboard is a standalone `Form` with its own `.Designer.cs`
  (visual inheritance was removed — it made the VS Designer fragile).
- All data access lives in code-behind/repository classes; every query is
  parameterized (no string concatenation of user input) and owner/admin queries
  are scoped by `ShopId` or `OwnerId`.
- Checkout is one transaction: cart -> `Orders` -> per-shop `ShopOrders`
  (computed `CommissionAmount`/`ShopEarning`) -> `OrderItems`
  (computed `LineTotal`, discount stored) -> stock decrement (UPDLOCK +
  guarded update) -> cart cleared.
- Passwords are hashed with PBKDF2 (100,000 iterations, random salt,
  format `PBKDF2v2$iterations$salt$hash`; legacy `PBKDF2$...` hashes
  from earlier versions still verify).
- Delivery status sync: `Delivered`/`PickedUp` mark the parent `Orders.OrderStatus`
  as `Completed` once every shop in that order is finished, or
  `PartiallyCompleted` while other shops are still pending. Shop-owner earnings
  totals and the monthly chart count `Confirmed`, `Delivered` and `PickedUp`;
  the Admin commission report counts `Delivered` and `PickedUp`.

## Troubleshooting

| Symptom | Cause / Fix |
|---|---|
| `Cannot open database 'SportsHubDB' requested by the login. The login failed.` (4060) for **every** login, incl. SSMS | Database is in **SINGLE_USER** mode (e.g. `01_...Setup.sql` was interrupted after its `SET SINGLE_USER` step), and one pooled app connection holds the only slot. Fix: `ALTER DATABASE [SportsHubDB] SET MULTI_USER WITH ROLLBACK IMMEDIATE;` — if that fails with 5064, first `KILL` the blocking session (`SELECT session_id FROM sys.dm_exec_sessions WHERE database_id = DB_ID('SportsHubDB')`), then set MULTI_USER. |
| `Login failed for user 'AzureAD\...'` only when running from Visual Studio | VS is running as Administrator; the elevated AzureAD token is not matched by SQL Server. Either run VS normally, or use the SQL login (already configured — Mixed Mode + `sportshub` login). |
| `Login failed for user 'sportshub'` | SQL Server is not in Mixed Mode (`LoginMode != 2`), the `sportshub` login does not exist / has wrong password, or the DB is SINGLE_USER (see above). |
| App cannot connect to `DESKTOP-E31956Q\SQLEXPRESS` | The `App.config` connection string still has the author's machine name. Replace the `Data Source` value with your own SQL Server Express instance. |
| Build fails: `SportsHub.exe is locked by "SportsHub (PID)"` | The app is still running — close it, then rebuild. |
| Designer shows a form but a button is off-screen at runtime | Right-anchored controls whose parent panel `Size` was smaller during `InitializeComponent` get displaced. Keep parent `Size` = final size in the Designer and `Anchor = Top` (absolute positions) — see `ShopOwnerDashboardForm.Designer.cs`. Also reload the Designer tab from disk if VS had an old buffer open. |

## Known limitations (by design / demo scope)

- Local demo database credentials live in `App.config` (plaintext) —
  acceptable for a local class project, overridden by
  `SPORTSHUB_DB_PASSWORD` if desired. Never commit a real production password.
- `01_SportsHubDB_Setup.sql` drops and recreates `SportsHubDB`; run it only when
  you want to reset the demo.
- Legacy password hashes use the .NET Framework default PBKDF2 PRF (SHA1);
  new passwords use SHA256 (`PBKDF2v2`). Verification supports both.
- Single-instance desktop app: `Session.CurrentUser` is process-wide static
  state (no concurrent multi-user sessions in one process by design).
- Cart quantity is adjusted with `+`/`-`/`Remove` buttons in the cart footer;
  there is no per-product quantity picker on the storefront grid.
- The printable invoice is generated in memory from the most recent successful
  checkout of the current session; it is not persisted as a DB record.
- Review eligibility ("only purchased products") is enforced by populating the
  review dropdown from `OrderItems`; `Reviews` has no `UNIQUE (ProductId, UserId)`
  constraint backing the one-review-per-product upsert.
- Offer deactivation/deletion inside the owner dashboard is scoped by
  `ProductId` chosen from that shop's product list rather than by a stored
  `ShopId` on the `Offers` table.
