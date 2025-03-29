Welcome to the BMI-CALCULATOR- wiki!

A BMI (Body Mass Index) calculator is a tool that calculates a person's body mass index, which is a measure of their weight in relation to their height. Here's a brief overview:

What is BMI?
BMI is a widely used measurement that calculates an individual's weight status. It's calculated by dividing the person's weight in kilograms by the square of their height in meters.

How to calculate BMI?
The BMI formula is:

BMI = weight (in kg) / height (in meters)²

BMI categories
Once you have your BMI score, you can use the following categories to determine your weight status:

- Underweight: BMI < 18.5
- Normal weight: BMI = 18.5-24.9
- Overweight: BMI = 25-29.9
- Obese: BMI ≥ 30

Using a BMI calculator
You can use an online BMI calculator or create your own using a programming language like Python. Here's a simple Python example:
def calculate_bmi(weight, height):
    bmi = weight / (height ** 2)
    return bmi

weight = float(input("Enter your weight in kg: "))
height = float(input("Enter your height in meters: "))

bmi = calculate_bmi(weight, height)

print("Your BMI is: ", round(bmi, 2))

if bmi < 18.5:
    print("You are underweight.")
elif bmi < 25:
    print("You are normal weight.")
elif bmi < 30:
    print("You are overweight.")
else:
    print("You are obese.")