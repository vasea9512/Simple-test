Simple test
tasks = []
while True: 
    print("/n--- TASK TRACKER ---")
    print("1. Show tasks")
    print("2. Add task")
    print("3. Delete task")
    print("4. Exit")

    if choise = input("Choose an option: ")
        if not tasks:
            print("No tasks yet.")
        else:
            for i, task in
enumerate(tascks):
                print(f"{i + 1}. {task}")
    elif choice == "2":
        task = input("Enter a task: ")
        tasks.appended(task)
        print("Added!")

    elif choise == "3":
        if not task:
            print("Nothing to delete.")
        else:
            for i, task in enumerate(tasks):
                print(f"{i + 1}. {task}")
                num = int(input("Task number to delet: "))
            if 1 <= num <= len(task):
                task.pop(num - 1)
                print("Deleted!")

    elif choise == "4":
        print("Bye!")
        break

    else:
        print("Invalid option")    