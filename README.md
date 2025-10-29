def convert_length():
    print("\nLength Conversion Options:")
    print("1. Meters to Feet")
    print("2. Feet to Meters")
    choice = input("Choose option (1/2): ")
    value = float(input("Enter value: "))
    if choice == "1":
        print(f"{value} meters = {value * 3.28084:.2f} feet")
    elif choice == "2":
        print(f"{value} feet = {value / 3.28084:.2f} meters")
    else:
        print("Invalid choice.")

def convert_weight():
    print("\nWeight Conversion Options:")
    print("1. Kilograms to Pounds")
    print("2. Pounds to Kilograms")
    choice = input("Choose option (1/2): ")
    value = float(input("Enter value: "))
    if choice == "1":
        print(f"{value} kg = {value * 2.20462:.2f} pounds")
    elif choice == "2":
        print(f"{value} pounds = {value / 2.20462:.2f} kg")
    else:
        print("Invalid choice.")

def convert_temperature():
    print("\nTemperature Conversion Options:")
    print("1. Celsius to Fahrenheit")
    print("2. Fahrenheit to Celsius")
    choice = input("Choose option (1/2): ")
    value = float(input("Enter value: "))
    if choice == "1":
        print(f"{value}°C = {(value * 9/5) + 32:.2f}°F")
    elif choice == "2":
        print(f"{value}°F = {(value - 32) * 5/9:.2f}°C")
    else:
        print("Invalid choice.")

def convert_volume():
    print("\nVolume Conversion Options:")
    print("1. Liters to Gallons")
    print("2. Gallons to Liters")
    choice = input("Choose option (1/2): ")
    value = float(input("Enter value: "))
    if choice == "1":
        print(f"{value} liters = {value * 0.264172:.2f} gallons")
    elif choice == "2":
        print(f"{value} gallons = {value / 0.264172:.2f} liters")
    else:
        print("Invalid choice.")

def main():
    print("Welcome to the Multi-Unit Converter!")
    while True:
        print("\nMain Menu:")
        print("1. Convert Length")
        print("2. Convert Weight")
        print("3. Convert Temperature")
        print("4. Convert Volume")
        print("5. Exit")
        option = input("Choose an option (1-5): ")

        if option == "1":
            convert_length()
        elif option == "2":
            convert_weight()
        elif option == "3":
            convert_temperature()
        elif option == "4":
            convert_volume()
        elif option == "5":
            print("Thank you for using the converter!")
            break
        else:
            print("Invalid option. Please try again.")

main()
