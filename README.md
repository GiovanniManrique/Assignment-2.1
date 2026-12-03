# Assignment 2.1: Method overloading

A console program with a menu that calls overloaded math methods. C# coursework from the MSSA Cloud Application Development program.

| Program | File | What it does |
| --- | --- | --- |
| Overloaded math menu | `Program 2.1` | Offers four choices: add two integers, add three decimals, multiply two floats, or multiply three floats. It reads the numbers and prints the result using overloaded `Add` and `Multiply` methods in a `Mymath` class. Any choice other than 1, 2, or 3 runs the three-float multiplication. |

## Run it

The repo has one loose source file with no `.cs` extension and no project or solution. To run it, create a console project (`dotnet new console`), replace the contents of `Program.cs` with the file's code, and run `dotnet run`. Requires .NET 6 or later.
