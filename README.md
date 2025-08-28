🛒 Calculate Discount - Python Script

I created this Python script to calculate the final price of an item after applying a discount.
If the discount is 20% or higher, the script applies the discount. If not, it returns the original price.
I built this project to practice functions, conditionals, and user input in Python.

📂 Project Structure
calculate_discount/
│
├── calculate_discount.py     # My main Python script
└── README.md                 # My detailed documentation

✨ Features

I prompt users to enter the price and discount percentage.

I apply a discount only if it’s 20% or higher.

I clearly display the final price to the user.

I demonstrate:

Writing clean functions with parameters

Using if/else statements effectively

Converting user input to numbers

Performing arithmetic calculations

🖥️ How I Built It

I wrote a function:

def calculate_discount(price, discount_percent):
    if discount_percent >= 20:
        discount = (discount_percent / 100) * price
        final_price = price - discount
        return final_price
    else:
        return price


I ask the user to enter:

The original price

The discount percentage

My script prints:

The discounted price if the discount is 20% or higher

The original price if the discount is less than 20%

🚀 How to Run My Script
🔹 Requirements

Make sure you have Python 3 installed.
Check by running:

python --version


or

python3 --version

🔹 Run the Script

Clone my repository:

git clone https://github.com/BrieMaugham/calculate_discount.git


Go to the folder:

cd calculate_discount


Run the Python script:

python calculate_discount.py


or

python3 calculate_discount.py


Enter your values when prompted:

Enter the original price: 1000
Enter the discount percentage: 25


You’ll see:

The final price after discount is: 750.0

🔍 Example Runs
Original Price	Discount (%)	Final Price
1000	25	750.0
500	10	500.0 (No discount)
1200	30	840.0
🎯 What I Learned

I created this project to:

Write functions that accept parameters

Use if/else statements for decision-making

Convert user input into numbers

Perform basic math calculations

Practice clean coding structure and GitHub organization

📌 My Next Steps

I will add input validation to handle negative numbers or invalid discounts.

I plan to extend the script to handle multiple items at once.

I want to create a simple GUI for this program.

I will later explore Flask/Django to make it web-based.

🧑‍💻 About Me

I’m Bridie Maugham Dibora, a digital creator and aspiring software engineer.
I enjoy building simple, practical, and interactive solutions like this.
Find me on GitHub
 to see more of my work.

📜 License

I release this project under the MIT License so anyone can use and improve it.
