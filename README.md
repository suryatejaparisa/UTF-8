# UTF-8
# Reasearch on Unicode Transformation Format – 8 Bit
## How Computer Recognizes UTF-8 Stream Bytes:

Each byte must wear a specific "label" at the front. So when a computer is reading the stream it never gets lost. The Unicode code point ranges from U+0000 to U+10FFFF and there exists 1,112,064 valid code points in total.

## The Leading-Bit Rule:

When a UTF-8 decoder reads a starting byte, it looks at the very beginning of the 8-bits and decodes the pattern as follows:

|**First Byte Pattern**|**Number of Leading 1s**|**Total Bytes in Character**|
|:---------------------|:-----------------------|:---------------------------|
|0xxxxxxx|0 ones|1 byte (Standard ASCII)|
|110xxxxx|2 ones|2 bytes (1 start + 1 continuation)|
|1110xxxx|3 ones|3 bytes (1 start + 2 continuations)|
|11110xxx|4 ones|4 bytes (1 start + 3 continuations)|

> [!IMPORTANT] 
> A byte starting with 10xxxxxx has only one leading 1, which tells the reader "I am a continuation byte, not a starting byte".

# Methods to check a specific Unicode code point uses which byte pattern.


## Method 1: Check the Code Point Range

UTF-8 assigns byte lengths based on strict hexadecimal boundaries:

|Code Point Range (Hex)|Max Bits Needed|UTF-8 Byte Length|Byte Template|
|:---------------------|:--------------|:----------------|:------------|
|U+0000 to U+007F|7 bits|1 byte|0xxxxxxx|
|U+0080 to U+07FF|11 bits|2 bytes|110xxxxx 10xxxxxx|
|U+0800 to U+FFFF|16 bits|3 bytes|1110xxxx 10xxxxxx 10xxxxxx|
|U+10000 to U+10FFFF|21 bits|4 bytes|11110xxx 10xxxxxx 10xxxxxx 10xxxxxx|


## Method 2: Count the Significant Binary Bits

Convert the hex value to binary and count how many bits it takes from its leftmost 1 to the end:
* 7 bits or fewer → 1 byte
* 8 to 11 bits → 2 bytes
* 12 to 16 bits → 3 bytes
* 17 to 21 bits → 4 bytes

> [!NOTE]
> There are 1,112,064 valid code points in total as mentioned in the start. But the highest value possible is 1,114,111. So the values range is 0 - 1,114,111 and remember "1,114,111" is 1,114,112th value. So even if 1,114,112 values are possible in total but why there are only 1,112,064 valid code points in total. Its beacause Unicode permanently bans a block of 2,048 numbers in the middle (U+D800 to U+DFFF) from being used as valid UTF-8 characters. i.e ( 1,114,112 (max possible values) - 1,112,064 (valid code points) = 2048. These 2048 values are surrogate positions strictly used for UTF-16 internal pairing.

# Lets take an example '₹' character and see how it was encoded in UTF-8 format.

The decimal Unicode value of the Indian Rupee sign (₹) is 8377.\
Now convert that decimal value to hexadecimal value which is U+20B9.\
Now convert that hexadecimal value to raw binary sequence which is as follows:
* 2 = 0010
* 0 = 0000
* B (11) = 1011
* 9 = 1001\
\
The raw binary sequence formed is 0010 0000 1011 1001.
## I used two methods (shown above) to find the byte pattern of '₹' character.
So as per Method 1:\
U+20B9 falls in 3rd category which is:
|U+0800 to U+FFFF|16 bits|3 bytes|1110xxxx 10xxxxxx 10xxxxxx|
|:--------------:|:-----:|:-----:|:------------------------:|

And as per Method 2:\
The 0010 0000 1011 1001 binary sequence has 14 bits(counting from leftmost 1) and falls in category 3.
* i.e 12 to 16 bits → 3 bytes.

Now filling the raw bits (10 0000 1011 1001) from LSB in 3 bytes format (1110xxxx 10xxxxxx 10xxxxxx) from LSB:
* Byte 1: 1110 + 00 10 = 11100010 (Hex: 0xE2)
* Byte 2: 10 + 0000 10 = 10000010 (Hex: 0x82)
* Byte 3: 10 + 11 1001 = 10111001 (Hex: 0xB9)

# So '₹' == E2 82 B9 (UTF-8)





<p align="right">
  Author: <a href="https://www.linkedin.com/in/parisasuryateja3027/">Parisa Surya Teja</a>
</p>
