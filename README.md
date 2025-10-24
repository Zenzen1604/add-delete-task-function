# add-delete-task-function
def delete_task(index):     with open("tasks.txt", "r") as f:         tasks = f.readlines()     if 0 &lt; index &lt;= len(tasks):         removed = tasks.pop(index - 1)         with open("tasks.txt", "w") as f:             f.writelines(tasks)         print(f"Deleted: {removed.strip()}")     else:         print("Invalid task number")
