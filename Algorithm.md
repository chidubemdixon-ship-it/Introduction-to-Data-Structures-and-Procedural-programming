Title: Sentence Analysis (Length, Words, Vowels)

STEP 1: Start

STEP 2: Read the sentence character by character until the final point is reached

STEP 3: Initialize counters
    length <- 0
    words <- 0
    vowels <- 0

STEP 4: Repeat for each character ch
    length <- length + 1
    IF ch = ' ' THEN
        words <- words + 1
    ELSE IF ch IN ['a','e','i','o','u','A','E','I','O','U'] THEN
        vowels <- vowels + 1
    END_IF
UNTIL ch = '.'

STEP 5: If length > 1 THEN
    words <- words + 1
END_IF

STEP 6: Print length, words, vowels

STEP 7: End

ALGORITHM SENTENCE_ANALYSIS
VAR
    ch: CHARACTER
    length, words, vowels: INTEGER

BEGIN
    Write("Enter a sentence ending with a point: ")

    length <- 0
    words <- 0
    vowels <- 0

    REPEAT
        Read(ch)
        length <- length + 1

        IF ch = ' ' THEN
            words <- words + 1
        ELSE IF ch IN ['a','e','i','o','u','A','E','I','O','U'] THEN
            vowels <- vowels + 1
        END_IF
    UNTIL ch = '.'

    IF length > 1 THEN
        words <- words + 1
    END_IF

    Write("Length: ", length)
    Write("Words: ", words)
    Write("Vowels: ", vowels)
END