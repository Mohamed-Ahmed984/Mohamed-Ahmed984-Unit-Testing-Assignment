# Coverage measurement

Mohamed Ahmed · Backend .NET

Coverlet counts executed lines and branch outcomes separately. A green build can still leave decision outcomes untested. The table records the unmodified legacy tests. Only the interactive ConsoleApp is excluded.

| Run | Project | Line coverage | Branch coverage |
|---|---|---:|---:|
| Legacy | Domain | 3.96% | 0% |
| Legacy | Application | 7.80% | 3.22% |
| Legacy | Infrastructure | 0% | 0% |

Run from DriveNow using `dotnet test --settings coverage.runsettings --collect:"XPlat Code Coverage"`.

![ReportGenerator baseline](../assignment/01-DriveNow/screenshots/legacy-baseline.png)
