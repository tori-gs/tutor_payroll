# tutor_payroll
#It says assignment 4, but it was assignment 3
#Project Overview -Assignment Overview
I am a payroll analyst for a tutoring service called SmartyPants. The tutors work at an hourly rate. I have inherited code from the previous analyst, who was attempting to create a Python system that would:

allow tutors to enter their shift hours, allow payroll to calculate the pay period salary, and allow payroll to display all tutors and their pay period salary at once.
#I pasted the following code to my notebook:
employees = {'Jan': {'hourly_rate': 23.50, 'hours': 0},
            'Maria': {'hourly_rate': 35.25, 'hours': 0,
            'Renee': {'hourly_rate': 30.50, 'hours': 0},
            'Haruka': {'hourly_rate': 38.00, 'hours': 0}
            'Samir': {'hourly_rate': 24.75, 'hours': 0}}
#I read the error code that the interpreter returned which was a Syntax Error
#I address the error and looked an the next error, which was was also a Syntax Error
#I pasted the following code inside the notebook:
def function1(name, shift_hours):
    new_hours = employees[name]['total_hour'] + shift_hours
    employees[name]['total_hour'] = new_hours
#I renamed the function
#I tested the function by calling it and entered the parmeters 'Renee" for name and 8 for shift_hours & I found a Key Error
#I changed line 2 of the function definition and line 3 of the function definition for the function call to work properly
#I reran the function definition and function call
#I added the shift hours for 6 employees
#I ran the following function: 
def function2(name):
return employees[name]['hourly_rate'] * employees[name]['total_hours']
-the function was for: 
define a function that will calculate a tutor's total salary based on their hourly rate and total hours worked
#I entered the following code to define a function that will display each tutor's name and salary for the pay period:
def function3():
  for employee in employees:
    salary = calculate_salary(employee)
    print(f'{employee} has earned $salary this pay period')
#I renamed the function
#found Maria's salary for the pay period
