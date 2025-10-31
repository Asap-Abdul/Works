
a1 = float(input("Enter the first term (a1): "))
r = float(input("Enter the common ratio (r): "))
n = int(input("Enter the term number (n): "))

# Calculate the nth term
nth_term = a1 * (r ** (n - 1))

# Display the result
print(f"The {n}th term of the geometric sequence is: {nth_term}")
