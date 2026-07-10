import string 
import random
print("------------------------------- Welcome to the Password Generator! ---------------------------------")
length = int(input("Enter the desired length of your password: "))
print("Choose the types of characters to include in your password: ")
ans=yes
while ans.lower() == 'yes':
    include_uppercase = input("Include uppercase letters? (yes/no): ")
    include_lowercase = input("Include lowercase letters? (yes/no): ")
    include_digits = input("Include digits? (yes/no): ")
    include_special = input("Include special characters? (yes/no): ")

    character_pool = ""
    if include_uppercase.lower() == 'yes':
        character_pool += string.ascii_uppercase
    if include_lowercase.lower() == 'yes':
        character_pool += string.ascii_lowercase
    if include_digits.lower() == 'yes':
        character_pool += string.digits
    if include_special.lower() == 'yes':
        character_pool += string.punctuation

    if not character_pool:
        print("You must select at least one type of character. Please try again.")
        continue

    password = ''.join(random.choice(character_pool) for i in range(length))
    print(f"Generated Password: {password}")

    ans = input("Do you want to generate another password? (yes/no): ")
