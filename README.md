# Calculate-Exponent
Write a function to calculate the exponentiation of a number.  Input: 2, 4 Output: 16 (2 x 2 x 2 x 2)

int calculateExponent(int base, int exponent) {
    int result = 1;
    for (int i = 0; i < exponent; i++) {
        result *= base;
    }
    return result;
}

