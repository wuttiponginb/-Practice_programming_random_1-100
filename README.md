import random

count = 0
number = random.randint(1 , 100)
while True:
    player = int(input("Enter your guess: "))
    count += 1
    if count < 7:
        if player != number:
            if player > number:
                print("Your guess is too high")
            elif player < number:
                print("Your guess is too low")
        elif player == number:
            print("You win ,Your Number of guesses is %d"%count)
            again = str(input("You want to try again?,yes or no:"))
            if again == "yes" or again == "YES":
                count = count - count
            elif again == "no" or again == "NO":
                break
            else:
                print("Please enter yes or no")
    else:
        print("You lose")
        print("the number is %d" % number)
        again = str(input("You want to try again?,yes or no:"))
        if again == "yes" or again == "YES":
            count = count - count
        elif again == "no" or again == "NO":
            break
        else:
            print("Please enter yes or no")

### ไม่ว่าผู้ใช้จะพิมพ์แบบไหน
# YES → .lower() → "yes"
# Yes → .lower() → "yes"
# yEs → .lower() → "yes"
# yes → .lower() → "yes"

#if again.lower() == "yes":
#   print("เล่นอีกครั้ง")
