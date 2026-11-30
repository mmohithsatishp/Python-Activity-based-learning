  # Python-Activity-based-learning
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
            print(f"Incentive : Rs.{incentive:1
