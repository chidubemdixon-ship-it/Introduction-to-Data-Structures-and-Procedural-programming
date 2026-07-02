# Problem 1: Sum of Distinct Elements from Two Sets

ALGORITHM SUM_DISTINCT_ELEMENTS
VAR
    set1: ARRAY [1..4] OF INTEGER
    set2: ARRAY [1..5] OF INTEGER
    sum, i, j, found: INTEGER

BEGIN
    sum <- 0

    FOR i <- 1 TO 4 DO
        found <- 0
        FOR j <- 1 TO 5 DO
            IF set1[i] = set2[j] THEN
                found <- 1
            END_IF
        END_FOR

        IF found = 0 THEN
            sum <- sum + set1[i]
        END_IF
    END_FOR

    FOR i <- 1 TO 5 DO
        found <- 0
        FOR j <- 1 TO 4 DO
            IF set2[i] = set1[j] THEN
                found <- 1
            END_IF
        END_FOR

        IF found = 0 THEN
            sum <- sum + set2[i]
        END_IF
    END_FOR

    Write("Sum of distinct elements: ", sum)
END

# Problem 2: Dot Product and Orthogonality

PROCEDURE dot_product(v1: ARRAY [1..n] OF REAL, v2: ARRAY [1..n] OF REAL, n: INTEGER, OUT ps: REAL)
VAR
    i: INTEGER
BEGIN
    ps <- 0
    FOR i <- 1 TO n DO
        ps <- ps + v1[i] * v2[i]
    END_FOR
END_PROCEDURE

ALGORITHM CHECK_ORTHOGONAL_PAIRS
VAR
    v1, v2: ARRAY [1..100] OF REAL
    ps: REAL
    pairs, n, i: INTEGER
BEGIN
    Read(pairs)

    FOR i <- 1 TO pairs DO
        Read(n)
        Read(v1[1..n])
        Read(v2[1..n])

        CALL dot_product(v1, v2, n, ps)

        IF ps = 0 THEN
            Write("Pair ", i, " are orthogonal")
        ELSE
            Write("Pair ", i, " are not orthogonal")
        END_IF
    END_FOR
END

# Problem 2 (Modified): Using dot_product as a Function

FUNCTION dot_product(v1: ARRAY [1..n] OF REAL, v2: ARRAY [1..n] OF REAL, n: INTEGER): REAL
VAR
    i: INTEGER
    result: REAL
BEGIN
    result <- 0
    FOR i <- 1 TO n DO
        result <- result + v1[i] * v2[i]
    END_FOR
    RETURN result
END_FUNCTION

ALGORITHM CHECK_ORTHOGONAL_PAIRS_WITH_FUNCTION
VAR
    v1, v2: ARRAY [1..100] OF REAL
    ps: REAL
    pairs, n, i: INTEGER
BEGIN
    Read(pairs)

    FOR i <- 1 TO pairs DO
        Read(n)
        Read(v1[1..n])
        Read(v2[1..n])

        ps <- dot_product(v1, v2, n)

        IF ps = 0 THEN
            Write("Pair ", i, " are orthogonal")
        ELSE
            Write("Pair ", i, " are not orthogonal")
        END_IF
    END_FOR
END