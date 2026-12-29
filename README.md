# Gym Management System

A small C#/.NET Framework gym scheduling demonstration. The project models halls,
equipment, exercises, plans, trainers, customers, and scheduled exercise times.

## Requirements

- Windows
- Visual Studio 2015 or newer with:
  - `.NET desktop development` workload
  - .NET Framework 4.5.2 Developer Pack
- A solution build tool such as `MSBuild` or Visual Studio

## Project structure

```text
Gym-managemengt-system/
├── GYM.sln
├── README.md
└── src/
    └── GYM/
        ├── GYM.csproj
        ├── Program.cs
        ├── MainForm.cs
        ├── MainForm.Designer.cs
        ├── MainForm.resx
        └── domain model and scheduling classes
```

The current `Program.Main` method creates in-memory sample data and prints trainer
timetable details to the console.

## Run with Visual Studio

1. Open `GYM.sln`.
2. Set `GYM` as the startup project if it is not already selected.
3. Select **Debug** and **Any CPU**.
4. Press **F5**, or select **Build > Build Solution** and then **Start**.

## Run from a Developer Command Prompt

From the repository root:

```powershell
msbuild GYM.sln /p:Configuration=Debug /p:Platform="Any CPU"
.\src\GYM\bin\Debug\GYM.exe
```

If `msbuild` is not in `PATH`, open **Developer Command Prompt for Visual Studio**
and run the same commands.

## Build configurations

- `Debug`: useful for development and debugging
- `Release`: optimized build; output is written to `src\GYM\bin\Release`

To build Release:

```powershell
msbuild GYM.sln /p:Configuration=Release /p:Platform="Any CPU"
```
