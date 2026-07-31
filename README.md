def is_perfect_number(number):
    if number < 2:
        return False

    divisors_sum = sum(
        divisor for divisor in range(1, number)
        if number % divisor == 0
    )

    return divisors_sum == number


if __name__ == "__main__":
    value = 28

    print(f"Number: {value}")
    print(f"Is perfect number: {is_perfect_number(value)}")
