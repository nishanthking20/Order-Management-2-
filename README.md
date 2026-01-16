# Order Management System

A simple order management system implemented in C, designed for managing products, user registrations, and orders. Users can register as customers or admins, login, and perform respective operations like placing orders or managing inventory.

## Features

- **User Registration**: Register new users with username, password, and role (admin or customer).
- **Login**: Secure login with password encryption/decryption using XOR.
- **Admin Functions**:
  - Add new products to inventory.
  - Check stock levels and update availability.
  - View top-selling items.
- **Customer Functions**:
  - Browse available products.
  - Place orders with quantity selection.
  - Apply coupons for discounts (e.g., PROMO10 for 10% off).
  - View order history.
- **Data Persistence**: Uses CSV files for storing user data, products, and purchase history.

## Prerequisites

- GCC compiler (e.g., MinGW on Windows).
- Windows environment (due to use of `conio.h` for password input).

## Building the Project

1. Ensure all source files are in the same directory: `index.c`, `login.c`, `registration.c`, `adminlogin.c`, `customerlogin.c`, and their respective headers.
2. Compile the project using GCC:

   ```
   gcc index.c login.c registration.c adminlogin.c customerlogin.c -o order_management.exe
   ```

   Alternatively, use the VS Code task "C/C++: gcc.exe build active file" if building individual files.

## Running the Project

1. After compilation, run the executable:

   ```
   ./order_management.exe
   ```

2. Follow the on-screen prompts to register, login, and perform operations.

## File Structure

- `index.c`: Main entry point of the application.
- `login.c` / `login.h`: Handles user login functionality.
- `registration.c` / `registration.h`: Manages user registration.
- `adminlogin.c` / `adminlogin.h`: Admin-specific operations.
- `customerlogin.c` / `customerlogin.h`: Customer-specific operations.
- `userdata.csv`: Stores user information.
- `product.csv`: Stores product inventory.
- `purchase_history.csv`: Stores order history.
- `.vscode/launch.json`: VS Code debugger configuration.

## Usage

1. **Start the Program**: Run the executable.
2. **Register**: Choose option 2 to register a new user.
3. **Login**: Choose option 1 to login.
   - **As Admin**: Manage products and stock.
   - **As Customer**: Browse products, place orders, view history.
4. **Exit**: Choose option 3 to exit.

## Notes

- Passwords are encrypted using XOR with key `0xFACA`.
- Ensure CSV files are present; the program creates them if missing with default data.
- This is a console-based application.