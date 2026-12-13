# DriveNow baseline

Mohamed Ahmed · Backend .NET

Before new tests, 5 legacy tests passed with 0 failures and 0 skipped. ConsoleApp is excluded because it hosts the interactive menu. The other three production assemblies remain in scope.

| Run | Project | Line coverage | Branch coverage |
|---|---|---:|---:|
| Legacy | Domain | 3.96% | 0% |
| Legacy | Application | 7.80% | 3.22% |
| Legacy | Infrastructure | 0% | 0% |

Run from DriveNow using `dotnet test --settings coverage.runsettings --collect:"XPlat Code Coverage"`.

![ReportGenerator baseline](screenshots/legacy-baseline.png)
