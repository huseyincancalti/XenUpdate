# Contributing

Bug reports, ideas and pull requests are welcome.

## Report a bug

Open an [issue](https://github.com/huseyincancalti/XenUpdate/issues/new) and include:

- XenUpdate version and Windows version
- The steps that lead to the problem
- A screenshot and the relevant lines from `%APPDATA%\XenUpdate\logs` (check them for personal paths first)

## Suggest a feature

Open an [issue](https://github.com/huseyincancalti/XenUpdate/issues/new) that says what you want to do and why.

## Send a pull request

You need Windows 10 or 11, the .NET 8 SDK or newer, and `winget`.

```bash
dotnet build XenUpdate.sln -c Release
dotnet test XenUpdate.sln -c Release
```

To run from Visual Studio 2022, open `XenUpdate.sln`, set `XenUpdate.App` as the startup project and start Visual Studio as Administrator.

Read [CLAUDE.md](CLAUDE.md) before touching startup, shutdown or window closing: it lists the rules that keep the process from staying alive after exit.

Branch from `main` (for example `fix/winget-timeout`). In the pull request, say what changed, why, and how you checked it.

## Translations

Copy `XenUpdate.App/Assets/Locales/en.json` to `<code>.json` in the same folder and translate the values. A test checks that English and Turkish have the same strings.

## Contact

karakedidub@gmail.com
