# Supermarket Management System

products = {
    1: {"name": "Rice", "price": 60, "stock": 20},
    2: {"name": "Sugar", "price": 45, "stock": 15},
    3: {"name": "Milk", "price": 30, "stock": 25},
    4: {"name": "Bread", "price": 40, "stock": 10},
    5: {"name": "Soap", "price": 35, "stock": 20}
}

cart = []


def show_products():
    print("\n--- Available Products ---")
    for number, product in products.items():
        print(
            f"{number}. {product['name']} - "
            f"₹{product['price']} - Stock: {product['stock']}"
        )


def buy_product():
    show_products()

    try:
        number = int(input("\nEnter product number: "))

        if number not in products:
            print("Invalid product number.")
            return

        quantity = int(input("Enter quantity: "))

        if quantity <= 0:
            print("Enter a valid quantity.")
        elif quantity > products[number]["stock"]:
            print("Not enough stock available.")
        else:
            product = products[number]

            cart.append({
                "name": product["name"],
                "price": product["price"],
                "quantity": quantity
            })

            product["stock"] -= quantity

            print("Product added to cart successfully!")

    except ValueError:
        print("Please enter valid numbers.")


def generate_bill():
    if not cart:
        print("\nCart is empty.")
        return

    print("\n===== BILL =====")
    total = 0

    for item in cart:
        amount = item["price"] * item["quantity"]
        print(
            f"{item['name']} x {item['quantity']} = ₹{amount}"
        )
        total += amount

    print("----------------")
    print(f"Total Amount: ₹{total}")
    print("Thank you for shopping!")


while True:
    print("\n===== Supermarket Management System =====")
    print("1. Show Products")
    print("2. Buy Product")
    print("3. Generate Bill")
    print("4. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        show_products()
    elif choice == "2":
        buy_product()
    elif choice == "3":
        generate_bill()
    elif choice == "4":
        print("Thank you!")
        break
    else:
        print("Invalid choice. Please try again.")
