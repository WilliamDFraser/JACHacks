# Debt Eliminator

A C# console app that helps someone with several debts see how long it would take to pay them off. You enter each debt, pick a payoff strategy, and the app works out the total cost and the number of months.

Built in one weekend at **JACHacks** (John Abbott College's hackathon), April 26–27, 2025.

## Why we built it

Many students and young adults carry more than one debt at once: a credit card, a phone plan, a student loan. It's hard to tell which one to pay first, or whether combining them would save money. We wanted a simple tool that takes the numbers you already know and shows the result of a payoff strategy, without needing a spreadsheet.

## What it does

1. **Enter your debts.** For each one you give a name, the amount left, the monthly interest rate (%) and the minimum monthly payment. Every input is checked: amounts and payments must be positive, the rate can't be negative and the name can't be empty. You can add as many debts as you like.
2. **Pick a strategy** from the menu:
   - **Debt consolidation:** combines all debts into one loan at the average interest rate, then pays it down with the combined minimum payments. Shows the **total paid** and the **number of months** needed.
   - **Snowball method:** pay the smallest debt first while paying the minimum on the rest. *This option is not finished.* The hackathon ended before the payoff loop was complete, so choosing it does not produce a result yet.
   - **Exit.**

The interface is drawn entirely in the console, with centred titles, boxed prompts and error messages.

## How it's built

- **C# / .NET 8** console application
- `DebtType.cs`: a class for one debt, with validation in its constructor and properties
- `Program.cs`: the input loop, reusable input helpers (`Get_Valid_Input`, `Get_Valid_Decimal_Input`, `Get_Valid_Choice`, `Get_Valid_Byte_Input`), the console drawing helpers and the strategy calculations

## How to run it

You need the [.NET 8 SDK](https://dotnet.microsoft.com/download).

```bash
git clone https://github.com/WilliamDFraser/JACHacks.git
cd JACHacks/DebtEliminator
dotnet run
```

Or open `DebtEliminator/DebtEliminator.sln` in Visual Studio and press F5.

## Team

Built by a team of three: William Domingue-Fraser ([WilliamDFraser](https://github.com/WilliamDFraser)), Susu-L and islam.

## What we'd do next

- Finish the snowball calculation, and add the avalanche method (highest interest first), which we started but cut for time
- Let the user set the extra monthly payment instead of a fixed $200
- Show a month-by-month payoff table and compare strategies side by side
