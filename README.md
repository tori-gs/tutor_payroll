
# tutor_payroll

*(Note: It says assignment 4, but it was assignment 3)*

# Project Overview - Assignment Overview

I am a payroll analyst for a tutoring service called SmartyPants. The tutors work at an hourly rate. I have inherited code from the previous analyst, who was attempting to create a Python system that would:
- Allow tutors to enter their shift hours
- Allow payroll to calculate the pay period salary
- Allow payroll to display all tutors and their pay period salary at once

I pasted the following code to my notebook:

employees = {
    'Jan': {'hourly_rate': 23.50, 'hours': 0},
    'Maria': {'hourly_rate': 35.25, 'hours': 0},
    'Renee': {'hourly_rate': 30.50, 'hours': 0},
    'Haruka': {'hourly_rate': 38.00, 'hours': 0},
    'Samir': {'hourly_rate': 24.75, 'hours': 0}
}

I pasted the following code inside the notebook:

def update_hours(name, shift_hours):
    new_hours = employees[name]['hours'] + shift_hours
    employees[name]['hours'] = new_hours

I renamed the function. I tested the function by calling it and entered the parameters 'Renee' for name and 8 for shift_hours & I found a KeyError. I changed line 2 of the function definition and line 3 of the function definition for the function call to work properly. I reran the function definition and function call. I added the shift hours for 6 employees.

I ran the following function to calculate a tutor's total salary based on their hourly rate and total hours worked:

def calculate_salary(name):
    return employees[name]['hourly_rate'] * employees[name]['hours']

I entered the following code to define a function that will display each tutor's name and salary for the pay period:

def display_payroll():
    for employee in employees:
        salary = calculate_salary(employee)
        print(f'{employee} has earned ${salary:.2f} this pay period')

I renamed the function and found Maria's salary for the pay period.
