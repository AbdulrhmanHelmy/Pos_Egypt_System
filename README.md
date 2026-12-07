# POS Egypt System

A .NET 8 and WPF point-of-sale prototype. The UI targets Windows, and the core project defines domain models and service contracts. The infrastructure project implements persistence, authentication, inventory, shifts, and financial workflows.

| Project | Role |
| --- | --- |
| [Pos_Egypt.UI](Pos_Egypt.UI) | WPF desktop application |
| [HeCashier.Core](HeCashier.Core) | Domain types and service contracts |
| [HeCashier.Infrastructure](HeCashier.Infrastructure) | Data access and business services |
| [HeCashier.Tests](tests/HeCashier.Tests) | Foundation, schema, financial, and inventory tests |

From a Windows development environment with the .NET 8 SDK, run `dotnet run --project Pos_Egypt.UI` for the desktop application or `dotnet test tests/HeCashier.Tests` for the test suite.
