# Windows Forms Calculators

Two small C# desktop calculators demonstrating event handlers, numeric input and arithmetic operations.

## Projects

| Version | Solution | Interaction |
| --- | --- | --- |
| Keypad calculator | [calculator 1](calculator%201/WindowsFormsApplication2.sln) | Enter digits, choose an operator, enter the second value and evaluate |
| Two-input calculator | [calcolator 2](calcolator%202/WindowsFormsApplication5.sln) | Enter two values and select an arithmetic radio button |

Both project files target **.NET Framework 4.5** and use Windows Forms.

## Run on Windows

1. Clone the repository.
2. Open either `.sln` file in Visual Studio with C# desktop development support.
3. Install the required .NET Framework targeting support, or retarget in a separate working copy if your toolchain no longer supports 4.5.
4. Build the solution and press `F5` to start the form.

These are .NET Framework projects; `dotnet run` is not the documented entry point.

## Try it

- In the keypad version, calculate `12 + 3` using the buttons; the result should be `15`.
- In the two-input version, enter `12` and `3`, then choose multiplication; the result should be `36`.

The first version uses integer conversion and integer arithmetic. Invalid text, decimal separators and division by zero are not comprehensively handled. Treat both as learning projects. No application screenshots are checked into the repository.
