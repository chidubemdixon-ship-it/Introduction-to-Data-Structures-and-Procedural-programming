STEP 1: Start

STEP 2: Read the value of n

STEP 3: If (n % 2 == 0)
    PRINT EVEN
    ELSE 
        PRINT ODD
STEP 4: End



ALGORITHM EVEN or ODD num
VAR
    n: INTEGER

BEGIN
    Write("Enter an integer: ")
    Read(n)

    IF (n mod 2 = 0) THEN
        Write("EVEN")
    ELSE
        PRINT("ODD")
    END_IF
END


Title: Find the Largest of Three Numbers

STEP 1: Start

STEP 2: Read three numbers and print the largest

STEP 3: Read n3, n4, n5
    IF n3 >= n4 AND n3 >= n5 THEN
        PRINT n3
    ELSE IF n4 >= n3 AND n4 >= n5 THEN
        PRINT n4
    ELSE
        PRINT n5
    END_IF

STEP 4: End

ALGORITHM LARGEST_OF_THREE
VAR
    n3, n4, n5: INTEGER

BEGIN
    Write("Enter three integers: ")
    Read(n3, n4, n5)

    IF n3 >= n4 AND n3 >= n5 THEN
        Write("LARGEST: ", n3)
    ELSE IF n4 >= n3 AND n4 >= n5 THEN
        Write("LARGEST: ", n4)
    ELSE
        Write("LARGEST: ", n5)
    END_IF
END



