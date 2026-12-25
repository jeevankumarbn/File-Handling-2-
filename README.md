name = input("Enter the name: ")

try:
    with open("friends.txt", "r") as file:
        contents = file.readlines()

        for char in contents:
            if char.strip().lower() == name.lower():
                break
        else:
            raise Exception("Not Found!")

except Exception as e:
    print("Error:", e)

else:
    print("Found!")

finally:
    print("Task Done.")
