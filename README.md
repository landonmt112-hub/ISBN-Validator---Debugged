# ISBN-Validator---Debugged
I debugged an ISBN validator for both 10 and 13 digits 
def validate_isbn(isbn, length):
    # Requirement 4: Check if the length matches the input
    if len(isbn) != length:
        print(f'ISBN-{length} code should be {length} digits long.')
        return

    # Requirement 8: Check for non-numeric characters (excluding the last character)
    if not isbn[0:length-1].isdigit():
        print('Invalid character was found.')
        return
    
    # Check the last character (could be 'X' in ISBN-10)
    last_char = isbn[length-1].upper()
    if not (last_char.isdigit() or (length == 10 and last_char == 'X')):
        print('Invalid character was found.')
        return

    # Convert the main digits to a list of integers
    main_digits_list = [int(digit) for digit in isbn[0:length-1]]

    # Determine which calculation to use
    if length == 10:
        expected_check_digit = calculate_check_digit_10(main_digits_list)
    else:
        expected_check_digit = calculate_check_digit_13(main_digits_list)

    # Requirement 11: Compare the given digit against the calculated one
    if last_char == expected_check_digit:
        print('Valid ISBN Code.')
    else:
        print('Invalid ISBN Code.')

def calculate_check_digit_10(main_digits_list):
    digits_sum = 0
    # Multiply each of the first 9 digits by weight (10 down to 2)
    for index, digit in enumerate(main_digits_list):
        digits_sum += digit * (10 - index)
    
    result = 11 - (digits_sum % 11)
    
    if result == 11:
        return '0'
    elif result == 10:
        return 'X'
    else:
        return str(result)

def calculate_check_digit_13(main_digits_list):
    digits_sum = 0
    # Multiply by 1 and 3 alternately
    for index, digit in enumerate(main_digits_list):
        if index % 2 == 0:
            digits_sum += digit * 1
        else:
            digits_sum += digit * 3
    
    result = 10 - (digits_sum % 10)
    
    if result == 10:
        return '0'
    else:
        return str(result)

def main():
    user_input = input('Enter ISBN and length: ')
    
    # Requirement 6: Ensure comma-separated input
    if ',' not in user_input:
        print('Enter comma-separated values.')
        return

    parts = user_input.split(',')
    isbn = parts[0].strip()
    
    # Requirement 7: Ensure length is a valid number
    try:
        length = int(parts[1].strip())
    except ValueError:
        print('Length must be a number.')
        return

    # Validate that length is either 10 or 13
    if length == 10 or length == 13:
        validate_isbn(isbn, length)
    else:
        print('Length should be 10 or 13.')

if __name__ == "__main__":
    main()
