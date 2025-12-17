STRUCTURE Fraction
    DECLARE numerator AS INTEGER
    DECLARE denominator AS INTEGER
END STRUCTURE

FUNCTION findMax(Fraction a, Fraction b, Fraction c) RETURNS Fraction
    DECLARE maxFraction AS Fraction

    IF (a.numerator * a.denominator > b.numerator * b.denominator) AND (a.numerator * a.denominator > c.numerator * c.denominator) THEN
        maxFraction = a
    ELSE IF (b.numerator * b.denominator > c.numerator * c.denominator) THEN
        maxFraction = b
    ELSE
        maxFraction = c
    END IF

    RETURN maxFraction
END FUNCTION
