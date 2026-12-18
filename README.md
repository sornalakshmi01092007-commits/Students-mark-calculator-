# Students-mark-calculator-

print("================================")
print("     STUDENT MARKS CALCULATOR")
print("================================")

name = input("Enter student name: ")
roll_no = input("Enter roll number: ")

subjects = ["English", "Maths", "Python",
            "Physics", "Chemistry"]

marks = []

for subject in subjects:
    while True:
        try:
            mark = int(input("Enter " + subject + " marks: "))

            if 0 <= mark <= 100:
                marks.append(mark)
                break
            else:
                print("Enter marks between 0 and 100")

        except ValueError:
            print("Please enter a valid number")

total = sum(marks)
average = total / len(subjects)
percentage = (total / 500) * 100

if min(marks) < 35:
    grade = "F"
    result = "FAIL"
elif percentage >= 90:
    grade = "O"
    result = "PASS"
elif percentage >= 80:
    grade = "A+"
    result = "PASS"
elif percentage >= 70:
    grade = "A"
    result = "PASS"
elif percentage >= 60:
    grade = "B"
    result = "PASS"
else:
    grade = "C"
    result = "PASS"

print("\n========== STUDENT REPORT ==========")
print("Name:", name)
print("Roll Number:", roll_no)
print("Total Marks:", total, "/ 500")
print("Average:", average)
print("Percentage:", percentage, "%")
print("Grade:", grade)
print("Result:", result)
print("====================================")
