🌟 # Welcome to the InOut App Wiki
InOut App is a fun, colorful, and powerful Java CLI tool for tracking your 💰 income and 💸 expenses.
It turns plain numbers into visual, easy-to-read summaries with colors, emojis, budget alerts, and even a sleek HTML report you can open in your browser.

✨ # Features
➕ Add, 📄 View, ✏️ Edit, ❌ Delete expenses by category:
🍔 Food
💡 Bills
🎉 Pleasure
💰 Savings
📥 Income
🎨 Color & emoji for each category (easy to spot!)
💵 Set your income and monthly budget limit
🔄 Auto-calculate your remaining budget
🚨 Alerts when you’re close to your limit
🌐 Generate a beautiful HTML report
🗣️ Simple English-only commands for everyone

🚀 How to Run:

# Compile the project
javac -d out src/model/*.java src/service/*.java src/util/*.java src/report/*.java src/cli/InOutApp.java

# Run the app:
java -cp out cli.InOutApp

# Generate % view HTML report
1. In the app run:
report or simply r
2. Open your browser:
open resources/expenses_report.html   # macOS

🛠️ # Commands
Command | Shortcut | Description
-- | -- | --
add | a | ➕ Add an expense
list | l | 📄 List all expenses
edit | e | ✏️ Edit an expense
delete | d | ❌ Delete an expense
summary | s | 📊 Show monthly summary
report | r | 🌐 Generate HTML report
help | h | 📜 Show help/commands menu
exit | 0 | 🚪 Exit the app

📂 # Project Structure
*model — Data models (Expense, Category, Budget)
*service — Business logic
*util — Utilities (colors, date)
*cli — Command-line interface
*report — HTML report generator
*resources — Output for reports

🗒️ # Requirements:
* ☕️ Java 8 or higher 

💡 # Tips:
📊 HTML report includes:
💵 Income
📅 Budget limit
💸 Total expenses
✅ Remaining budget
⚡ On macOS, open the report instantly with:
open resources/expenses_report.html

# Enjoy tracking your finances with InOut! ✨





