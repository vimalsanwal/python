FILE_NAME = "students.txt"

# Read all students from file
def read_students():
    students = []
    try:
        with open(FILE_NAME, "r") as file:
            for line in file:
                sid, name, age, course = line.strip().split(",")
                students.append({
                    "id": sid,
                    "name": name,
                    "age": age,
                    "course": course
                })
    except FileNotFoundError:
        pass
    return students

# Write all students to file
def write_students(students):
    with open(FILE_NAME, "w") as file:
        for s in students:
            file.write(f"{s['id']},{s['name']},{s['age']},{s['course']}\n")

# Add student
def add_student():
    students = read_students()
    sid = input("Enter Student ID: ")
    name = input("Enter Name: ")
    age = input("Enter Age: ")
    course = input("Enter Course: ")

    students.append({
        "id": sid,
        "name": name,
        "age": age,
        "course": course
    })

    write_students(students)
    print("✅ Student added successfully")

# View students
def view_students():
    students = read_students()
    if not students:
        print("No records found")
        return

    for s in students:
        print(f"ID: {s['id']} | Name: {s['name']} | Age: {s['age']} | Course: {s['course']}")

# Update student
def update_student():
    students = read_students()
    sid = input("Enter Student ID to update: ")
    found = False

    for s in students:
        if s["id"] == sid:
            s["name"] = input("Enter New Name: ")
            s["age"] = input("Enter New Age: ")
            s["course"] = input("Enter New Course: ")
            found = True
            break

    if found:
        write_students(students)
        print("✅ Student updated successfully")
    else:
        print("❌ Student not found")

# Delete student
def delete_student():
    students = read_students()
    sid = input("Enter Student ID to delete: ")

    new_students = [s for s in students if s["id"] != sid]

    if len(new_students) != len(students):
        write_students(new_students)
        print("✅ Student deleted successfully")
    else:
        print("❌ Student not found")

# Main menu
def main():
    while True:
        print("\n--- Student Management System ---")
        print("1. Add Student")
        print("2. View Students")
        print("3. Update Student")
        print("4. Delete Student")
        print("5. Exit")

        choice = input("Enter choice: ")

        if choice == "1":
            add_student()
        elif choice == "2":
            view_students()
        elif choice == "3":
            update_student()
        elif choice == "4":
            delete_student()
        elif choice == "5":
            print("👋 Exiting...")
            break
        else:
            print("❌ Invalid choice")

main()

