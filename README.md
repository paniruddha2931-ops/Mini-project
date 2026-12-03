from datetime import date

# SMART STUDENT EXPENSE TRACKER

expenses = []
budgets = {}


def get_month():
    return date.today().strftime("%Y-%m")


# 1. ADD EXPENSE
def add_expense():
    print("\n--- ADD NEW EXPENSE ---")

    title = input("Enter expense name: ").strip()

    if not title:
        print("Expense name cannot be empty.")
        return

    try:
        amount = float(input("Enter amount (Rs.): "))

        if amount <= 0:
            print("Amount must be greater than zero.")
            return

    except ValueError:
        print("Please enter a valid number.")
        return

    category = input(
        "Enter category (Food/Travel/Study/Other): "
    ).strip().title()

    if not category:
        category = "Other"

    expense_date = input(
        "Enter date (YYYY-MM-DD) or press Enter for today: "
    ).strip()

    if expense_date == "":
        expense_date = date.today().isoformat()
    else:
        try:
            date.fromisoformat(expense_date)
        except ValueError:
            print("Invalid date. Use YYYY-MM-DD.")
            return

    expenses.append({
        "title": title,
        "amount": amount,
        "category": category,
        "date": expense_date
    })

    print("Expense added successfully!")


# 2. VIEW ALL EXPENSES
def view_expenses():
    print("\n--- ALL EXPENSES ---")

    if not expenses:
        print("No expenses recorded yet.")
        return

    total = 0

    for number, item in enumerate(expenses, start=1):
        print(
            f"{number}. {item['date']} | "
            f"{item['title']} | {item['category']} | "
            f"Rs. {item['amount']:.2f}"
        )

        total += item["amount"]

    print(f"Total spending: Rs. {total:.2f}")


# 3. SET MONTHLY BUDGET
def set_monthly_budget():
    print("\n--- SET MONTHLY BUDGET ---")

    month = input(
        "Enter month (YYYY-MM), or press Enter for current month: "
    ).strip()

    if month == "":
        month = get_month()

    try:
        date.fromisoformat(month + "-01")
    except ValueError:
        print("Invalid month. Use YYYY-MM.")
        return

    try:
        amount = float(input("Enter budget amount (Rs.): "))

        if amount <= 0:
            print("Budget must be greater than zero.")
            return

    except ValueError:
        print("Please enter a valid number.")
        return

    budgets[month] = amount

    print(f"Budget for {month} set to Rs. {amount:.2f}")


# 4. VIEW BUDGET STATUS
def budget_status():
    print("\n--- BUDGET STATUS ---")

    month = input(
        "Enter month (YYYY-MM), or press Enter for current month: "
    ).strip()

    if month == "":
        month = get_month()

    budget = budgets.get(month)

    if budget is None:
        print("No budget has been set for this month.")
        return

    spent = sum(
        item["amount"]
        for item in expenses
        if item["date"].startswith(month)
    )

    remaining = budget - spent

    print(f"Month: {month}")
    print(f"Budget: Rs. {budget:.2f}")
    print(f"Spent: Rs. {spent:.2f}")
    print(f"Remaining: Rs. {remaining:.2f}")

    if remaining < 0:
        print("Alert: You have exceeded your budget!")
    else:
        print("You are within your budget.")


# 5. MONTHLY EXPENSE REPORT
def monthly_report():
    print("\n--- MONTHLY EXPENSE REPORT ---")

    month = input(
        "Enter month (YYYY-MM), or press Enter for current month: "
    ).strip()

    if month == "":
        month = get_month()

    month_items = [
        item for item in expenses
        if item["date"].startswith(month)
    ]

    if not month_items:
        print("No expenses found for this month.")
        return

    total = sum(item["amount"] for item in month_items)

    print(f"\nReport for {month}")
    print("-" * 45)

    category_totals = {}

    for item in month_items:
        category_totals[item["category"]] = (
            category_totals.get(item["category"], 0)
            + item["amount"]
        )

    for category, amount in category_totals.items():
        print(f"{category}: Rs. {amount:.2f}")

    print("-" * 45)
    print(f"Total expenses: Rs. {total:.2f}")

    if month in budgets:
        print(f"Monthly budget: Rs. {budgets[month]:.2f}")
        print(f"Balance: Rs. {budgets[month] - total:.2f}")


# MAIN MENU
def main():

    while True:

        print("\n====================================")
        print("   SMART STUDENT EXPENSE TRACKER")
        print("====================================")

        print("1. Add a new expense")
        print("2. View all expenses")
        print("3. Set monthly budget")
        print("4. View budget status")
        print("5. Generate monthly report")
        print("6. Exit")

        choice = input("Choose an option (1-6): ").strip()

        if choice == "1":
            add_expense()

        elif choice == "2":
            view_expenses()

        elif choice == "3":
            set_monthly_budget()

        elif choice == "4":
            budget_status()

        elif choice == "5":
            monthly_report()

        elif choice == "6":
            print("Thank you for using Smart Student Expense Tracker!")
            break

        else:
            print("Invalid choice. Please enter a number from 1 to 6.")


if __name__ == "__main__":
    main()
