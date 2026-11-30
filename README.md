# ==============================================================================
# PYTHON PROGRAMMING - ACTIVITY-BASED LEARNING PROJECT
# Student Name : Pedapudi Mohith Satish
# Roll Number  : N26V01A0261
# Repository   : Python-Activity-Based-Learning
# Description  : 10 Complete Case Studies (Strictly Within Assigned Syllabus)
# ==============================================================================

while True:
    print("\n" + "=" * 65)
    print("   PYTHON ACTIVITY-BASED LEARNING PROJECT (10 CASE STUDIES)")
    print("   Student: Pedapudi Mohith Satish | Roll No: N26V01A0261")
    print("=" * 65)
    print(" 1.  Case 1  (Problem #1)  : University Scholarship Allocation")
    print(" 2.  Case 2  (Problem #2)  : Progressive Electricity Billing")
    print(" 3.  Case 3  (Problem #4)  : Employee Payroll and Deduction Analysis")
    print(" 4.  Case 4  (Problem #13) : ATM Transaction Sequence Simulation")
    print(" 5.  Case 5  (Problem #27) : Advanced Numeric Pattern Generator")
    print(" 6.  Case 6  (Problem #29) : Password Policy Validation Engine")
    print(" 7.  Case 7  (Problem #35) : Text Compression Using Character Runs")
    print(" 8.  Case 8  (Problem #42) : Student Marks Matrix Analysis")
    print(" 9.  Case 9  (Problem #48) : Tuple-Based Employee Shift Conflict Detection")
    print(" 10. Case 10 (Problem #49) : Tuple-Based Product Catalogue Audit")
    print(" 11. Run ALL 10 Case Studies")
    print(" 0.  Exit")
    print("=" * 65)

    choice = input("Enter your choice (0-11): ").strip()

    if choice == "0":
        print("Exiting program. Thank you!")
        break

    if choice not in ("1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11"):
        print("Invalid choice! Please enter a number between 0 and 11.")
        continue

    # --------------------------------------------------------------------------
    # CASE STUDY 1: University Scholarship Allocation (Problem #1)
    # --------------------------------------------------------------------------
    if choice == "1" or choice == "11":
        print("\n" + "-" * 65)
        print("CASE STUDY 1: UNIVERSITY SCHOLARSHIP ALLOCATION (Problem #1)")
        print("-" * 65)

        applicants = [
            ("Aarav", [85, 90, 80], 88, 220000),
            ("Bhavna", [90, 85, 80], 92, 250000),
            ("Charan", [90, 85, 80], 92, 180000),
            ("Divya", [95, 45, 90], 90, 150000),
            ("Eshan", [78, 82, 80], 85, 350000),
        ]

        eligible = []
        for name, marks, attendance, income in applicants:
            total = 0
            min_mark = marks[0]
            for m in marks:
                total += m
                if m < min_mark:
                    min_mark = m
            aggregate = total / len(marks)

            if min_mark >= 50 and aggregate >= 75 and attendance >= 80 and income <= 300000:
                eligible.append((aggregate, attendance, -income, name, income))

        # Bubble sort descending by (aggregate, attendance, -income)
        n = len(eligible)
        for i in range(n):
            for j in range(0, n - i - 1):
                if eligible[j] < eligible[j + 1]:
                    eligible[j], eligible[j + 1] = eligible[j + 1], eligible[j]

        print("Ranked Scholarship Eligible Students:")
        rank = 1
        for agg, att, neg_inc, name, inc in eligible:
            print(f"Rank {rank}: {name} | Agg: {agg:.2f}% | Att: {att}% | Income: Rs.{inc}")
            rank += 1

    # --------------------------------------------------------------------------
    # CASE STUDY 2: Progressive Electricity Billing (Problem #2)
    # --------------------------------------------------------------------------
    if choice == "2" or choice == "11":
        print("\n" + "-" * 65)
        print("CASE STUDY 2: PROGRESSIVE ELECTRICITY BILLING (Problem #2)")
        print("-" * 65)

        monthly_usage = [("Jan", 90), ("Feb", 180), ("Mar", 210), ("Apr", 340)]
        prev_bill = 0.0

        print("Month | Units | Final Bill (Rs.) | Status")
        print("-" * 52)
        for month, units in monthly_usage:
            if units <= 100:
                energy = units * 3
            elif units <= 200:
                energy = (100 * 3) + (units - 100) * 5
            else:
                energy = (100 * 3) + (100 * 5) + (units - 200) * 8

            bill = energy + 50
            if units <= 100:
                bill = bill - (bill * 0.05)
            elif units > 300:
                bill = bill + (bill * 0.10)

            status = "Normal"
            if prev_bill > 0:
                increase_pct = ((bill - prev_bill) / prev_bill) * 100
                if increase_pct > 30:
                    status = f"UNUSUAL (+{increase_pct:.1f}%)"

            print(f"{month:5s} | {units:5d} | {bill:16.2f} | {status}")
            prev_bill = bill

    # --------------------------------------------------------------------------
    # CASE STUDY 3: Employee Payroll and Deduction Analysis (Problem #4)
    # --------------------------------------------------------------------------
    if choice == "3" or choice == "11":
        print("\n" + "-" * 65)
        print("CASE STUDY 3: EMPLOYEE PAYROLL AND DEDUCTION ANALYSIS (Problem #4)")
        print("-" * 65)

        employees = [
            ("E101", "Kiran Rao", 25000, 6, 2000),
            ("E102", "Meera Nair", 50000, 10, 5000),
        ]

        for eid, name, basic, ot_hrs, incentive in employees:
            hra = basic * 0.20
            da = basic * 0.10
            ot_pay = ot_hrs * 250
            gross = basic + hra + da + ot_pay + incentive
            pf = basic * 0.12

            if gross <= 30000:
                tax = 0.0
            elif gross <= 60000:
                tax = (gross - 30000) * 0.10
            else:
                tax = (30000 * 0.10) + (gross - 60000) * 0.20

            total_ded = pf + tax
            net_salary = gross - total_ded

            print("=" * 46)
            print(f"PAYSLIP | ID: {eid} | Name: {name}")
            print("-" * 46)
            print(f"Basic Pay : Rs.{basic:10.2f} | PF  : Rs.{pf:8.2f}")
            print(f"HRA (20%) : Rs.{hra:10.2f} | Tax : Rs.{tax:8.2f}")
            print(f"DA (10%)  : Rs.{da:10.2f} | Ded.: Rs.{total_ded:8.2f}")
            print(f"Overtime  : Rs.{ot_pay:10.2f}")
            print(f"Incentive : Rs.{incentive:10.2f}")
            print("-" * 46)
            print(f"Gross Pay : Rs.{gross:10.2f} | NET : Rs.{net_salary:8.2f}")
            print("=" * 46)

    # --------------------------------------------------------------------------
    # CASE STUDY 4: ATM Transaction Sequence Simulation (Problem #13)
    # --------------------------------------------------------------------------
    if choice == "4" or choice == "11":
        print("\n" + "-" * 65)
        print("CASE STUDY 4: ATM TRANSACTION SEQUENCE SIMULATION (Problem #13)")
        print("-" * 65)

        transactions = [
            ("D", 2000),
            ("W", 4000),
            ("W", 6000),
            ("W", 4500),
            ("W", 3000),
            ("D", -500),
        ]

        balance = 10000
        daily_withdrawn = 0
        deposits = 0
        withdrawals = 0
        rejected = 0

        for t_type, amount in transactions:
            if amount <= 0:
                print(f"REJECTED ({t_type}, {amount}): Amount must be positive.")
                rejected += 1
            elif t_type == "D":
                balance += amount
                deposits += 1
                print(f"DEPOSIT Rs.{amount} | New Balance: Rs.{balance}")
            elif t_type == "W":
                if amount > 5000:
                    print(f"REJECTED (W, {amount}): Exceeds per-transaction limit (Rs.5000).")
                    rejected += 1
                elif daily_withdrawn + amount > 8000:
                    print(f"REJECTED (W, {amount}): Exceeds daily withdrawal limit (Rs.8000).")
                    rejected += 1
                elif amount > balance:
                    print(f"REJECTED (W, {amount}): Insufficient balance.")
                    rejected += 1
                else:
                    balance -= amount
                    daily_withdrawn += amount
                    withdrawals += 1
                    print(f"WITHDRAW Rs.{amount} | New Balance: Rs.{balance}")

        print("-" * 55)
        print(f"Final Balance: Rs.{balance} | Deposits: {deposits} | Withdrawals: {withdrawals} | Rejected: {rejected}")

    # --------------------------------------------------------------------------
    # CASE STUDY 5: Advanced Numeric Pattern Generator (Problem #27)
    # --------------------------------------------------------------------------
    if choice == "5" or choice == "11":
        print("\n" + "-" * 65)
        print("CASE STUDY 5: ADVANCED NUMERIC PATTERN GENERATOR (Problem #27)")
        print("-" * 65)

        n = 5
        if n < 2 or n > 9:
            print("Error: Dimension must be between 2 and 9.")
        else:
            # Upper half including middle row
            for i in range(1, n + 1):
                line = ""
                for s in range(n - i):
                    line += " "
                line += str(i)
                if i > 1:
                    for s in range(2 * i - 3):
                        line += " "
                    line += str(i)
                print(line)

            # Lower half
            for i in range(n - 1, 0, -1):
                line = ""
                for s in range(n - i):
                    line += " "
                line += str(i)
                if i > 1:
                    for s in range(2 * i - 3):
                        line += " "
                    line += str(i)
                print(line)

    # --------------------------------------------------------------------------
    # CASE STUDY 6: Password Policy Validation Engine (Problem #29)
    # --------------------------------------------------------------------------
    if choice == "6" or choice == "11":
        print("\n" + "-" * 65)
        print("CASE STUDY 6: PASSWORD POLICY VALIDATION ENGINE (Problem #29)")
        print("-" * 65)

        passwords = ["Secure@2026", "admin1234", "Weak!!!9", "short1A!"]
        banned = ["password", "admin", "1234"]
        specials = "!@#$%^&*"

        for pwd in passwords:
            errors = []
            if len(pwd) < 8:
                errors.append("Length must be at least 8 characters.")

            has_upper = False
            has_lower = False
            has_digit = False
            has_special = False
            has_triple = False

            for i in range(len(pwd)):
                ch = pwd[i]
                if "A" <= ch <= "Z":
                    has_upper = True
                elif "a" <= ch <= "z":
                    has_lower = True
                elif "0" <= ch <= "9":
                    has_digit = True
                elif ch in specials:
                    has_special = True

                if i >= 2 and pwd[i] == pwd[i - 1] == pwd[i - 2]:
                    has_triple = True

            if not has_upper:
                errors.append("Missing uppercase letter.")
            if not has_lower:
                errors.append("Missing lowercase letter.")
            if not has_digit:
                errors.append("Missing digit.")
            if not has_special:
                errors.append("Missing special character.")
            if has_triple:
                errors.append("Contains 3 consecutive identical characters.")

            lower_pwd = pwd.lower()
            for word in banned:
                if word in lower_pwd:
                    errors.append(f"Contains prohibited substring '{word}'.")

            if len(errors) == 0:
                print(f"Password '{pwd}': VALID")
            else:
                print(f"Password '{pwd}': INVALID")
                for err in errors:
                    print("  -", err)

    # --------------------------------------------------------------------------
    # CASE STUDY 7: Text Compression Using Character Runs (Problem #35)
    # --------------------------------------------------------------------------
    if choice == "7" or choice == "11":
        print("\n" + "-" * 65)
        print("CASE STUDY 7: TEXT COMPRESSION USING CHARACTER RUNS (Problem #35)")
        print("-" * 65)

        samples = ["AAAAABBBCCDAA", "ABCDEF", "WWWWWWWWWW"]

        for text in samples:
            encoded = ""
            count = 1
            for i in range(1, len(text)):
                if text[i] == text[i - 1]:
                    count += 1
                else:
                    encoded += text[i - 1] + str(count)
                    count = 1
            encoded += text[-1] + str(count)

            orig_len = len(text)
            enc_len = len(encoded)
            if enc_len < orig_len:
                verdict = f"Beneficial (Saved {orig_len - enc_len} chars)"
            else:
                verdict = "Not Beneficial (Original is shorter or equal)"

            print(f"Original: {text} (len={orig_len}) -> Encoded: {encoded} (len={enc_len}) | {verdict}")

    # --------------------------------------------------------------------------
    # CASE STUDY 8: Student Marks Matrix Analysis (Problem #42)
    # --------------------------------------------------------------------------
    if choice == "8" or choice == "11":
        print("\n" + "-" * 65)
        print("CASE STUDY 8: STUDENT MARKS MATRIX ANALYSIS (Problem #42)")
        print("-" * 65)

        students = ["Ananya", "Bharath", "Chitra", "Deepak"]
        subjects = ["Maths", "Physics", "Python"]
        marks_matrix = [
            [88, 52, 92],
            [76, 48, 85],
            [95, 65, 98],
            [60, 45, 70],
        ]

        top_score = -1
        topper = ""

        print("Student-Wise Performance:")
        for r in range(len(students)):
            total = 0
            for mark in marks_matrix[r]:
                total += mark
            avg = total / len(subjects)
            print(f"  {students[r]:8s} | Total: {total:3d} | Average: {avg:.2f}%")
            if total > top_score:
                top_score = total
                topper = students[r]

        print(f"\nTop Performer: {topper} (Total: {top_score})")

        print("\nSubject-Wise Analysis:")
        for c in range(len(subjects)):
            col_sum = 0
            for r in range(len(students)):
                col_sum += marks_matrix[r][c]
            sub_avg = col_sum / len(students)
            flag = " [LOW AVERAGE]" if sub_avg < 60 else ""
            print(f"  {subjects[c]:8s} | Class Average: {sub_avg:.2f}%{flag}")

    # --------------------------------------------------------------------------
    # CASE STUDY 9: Tuple-Based Employee Shift Conflict Detection (Problem #48)
    # --------------------------------------------------------------------------
    if choice == "9" or choice == "11":
        print("\n" + "-" * 65)
        print("CASE STUDY 9: EMPLOYEE SHIFT CONFLICT DETECTION (Problem #48)")
        print("-" * 65)

        shifts = [
            ("Ravi", "Mon", 9, 13),
            ("Ravi", "Mon", 12, 16),
            ("Ravi", "Mon", 16, 20),
            ("Sneha", "Tue", 10, 14),
            ("Sneha", "Tue", 11, 13),
            ("Sneha", "Wed", 10, 14),
        ]

        conflicts = 0
        n = len(shifts)

        for i in range(n):
            emp1, day1, s1, e1 = shifts[i]
            for j in range(i + 1, n):
                emp2, day2, s2, e2 = shifts[j]
                if emp1 == emp2 and day1 == day2:
                    if s1 < e2 and s2 < e1:
                        print(f"CONFLICT: {emp1} on {day1} -> ({s1}:00-{e1}:00) overlaps ({s2}:00-{e2}:00)")
                        conflicts += 1

        print(f"Total Shift Conflicts Detected: {conflicts}")

    # --------------------------------------------------------------------------
    # CASE STUDY 10: Tuple-Based Product Catalogue Audit (Problem #49)
    # --------------------------------------------------------------------------
    if choice == "10" or choice == "11":
        print("\n" + "-" * 65)
        print("CASE STUDY 10: TUPLE-BASED PRODUCT CATALOGUE AUDIT (Problem #49)")
        print("-" * 65)

        catalogue = (
            ("P01", "Notebook", 60.0, 25),
            ("P02", "Pen Pack", 120.0, 6),
            ("P03", "Stapler", -45.0, 10),
            ("P04", "Marker", 35.0, -3),
            ("P05", "Folder", 40.0, 8),
        )

        total_value = 0.0
        invalid_records = []
        reorder_items = []

        for pid, name, price, stock in catalogue:
            if price <= 0 or stock < 0:
                invalid_records.append((pid, name, price, stock))
            else:
                item_val = price * stock
                total_value += item_val
                if stock < 10:
                    reorder_items.append((pid, name, stock))

        print("Invalid Catalogue Records:")
        for pid, name, price, stock in invalid_records:
            print(f"  {pid} - {name} (Price: {price}, Stock: {stock})")

        print(f"\nTotal Valid Inventory Value: Rs.{total_value:.2f}")

        print("\nItems Requiring Replenishment (Stock < 10):")
        for pid, name, stock in reorder_items:
            print(f"  {pid} - {name} (Remaining: {stock})")
