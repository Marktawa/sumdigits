# Sum the digits of an integer

<!-- Repo name: sumdigits -->

<!--
## Sections
- Introduction
- Prerequisites
- First Steps
- Conclusion 
-->

## Introduction 

Summing the digits of any integer is an interesting problem to solve. It's even more interesting if you approach the solution without using any loops or arrays. This article does just that.

*Write a program that sums the digits of an integer, `num`*

**Example 1:**

```
Input: num = 87
Output: 15
Explanation: The process is
87 --> 8 + 7 --> 15
```

**Example 2:**

```
Input: num = 2
Output: 2
```

**Constraints:**
- `0 ≤ num ≤ 2³¹ - 1`, that is, non-negative integers only

<!-- - Could you do it without any loops or arrays ? -->

## Prerequisites

To follow along with the article you need to have a programming background. This article uses the Go programming language so knowledge of Go will help out. You can familiarise yourself with the language by visiting the [Go Tour page]([https://go.dev/tour](https://go.dev/tour)).

Knowledge of mathematical and logical concepts also helps, as the article mostly uses mathematical concepts to approach the problem.

You can test the code locally if you have Go installed. If not, you can [download and install Go]([https://go.dev](https://go.dev)). Another option is to use an online tool like [the Go Playground]([https://go.dev/play](https://go.dev/play)).

## Theory

Algorithm 
- Extract digits
- Sum digits
- Return sum

For the first steps we will take, let's think about the formula or algorithm we will use. What process does one go through to add digits of a number mentally? Probably it involves separating each digit individually then adding them one by one until you get the sum.

<!-- Add an explanation on what an integer is. Include examples of integers and examples of non-integers. -->

For us to solve the problem gently, we will break it into small bits. We will just start with two digit numbers then progress from there. We can omit single digit numbers as the sum and the number are the same.

The idea is to draw out a pattern in each stage. The ultimate hope is to find a pattern that can lead to an algorithm that solves the problem.

## Two Digit numbers

<!-- Show illustration of first digit and last digit to make things clear -->

Before we begin, it is important to clarify what is meant by the last digit and first digit. The last digit of a number is the rightmost digit of the number. The first digit is the leftmost digit of the number.

```plaintext
             8       5
             ↑       ↑
            first   last 
            digit   digit
```

The formula for finding the sum of a two digit integer involves extracting the digits first then finding the sum.

- Algorithm
  - Extract last digit
  - Extract first digit
  - Sum the digits

### Extract last digit

If a number has more than one digit, we need to first find a way to extract the digits of an integer. One way to do this is by making use of the `%` (pronounced modulo) operator. This gives the remainder when you divide a number by another number. For example, `5 / 2 = 2 remainder 1` therefore `5 % 2 = 1`.

Now, if you take a number modulo 10, the answer is always the last digit of that number.

<!-- Look for supporting theorems -->
Why does this work? Any integer, `n` can be written in the form:

```
n = 10 × q + r
```

Where:
- `10` is the divisor
- `q` is the quotient
- `r` is the remainder
- `0 ≤ r < 10` 

This is derived from the
[Division algorithm](https://en.wikipedia.org/wiki/Euclidean_division).
Every digit except the last sits in a tens, hundreds, or higher place, so it contributes a multiple of 10. For example:

```plaintext
385 = 10 × 38 + 5
```

The remainder `r` is exactly the last digit.

Thus:

```plaintext
89 % 10 = 9
2 % 10 = 2
23005 % 10 = 5
```

To test this in Golang, we can create a program that returns the last digit of a number by finding the modulo 10 of the given number.

Create a file named `mod10.go`:
```sh
touch mod10.go
```

```go
// Extract last digit, mod10.go
package main

import "fmt"

func mod10(num int)int {
  return num%10
}

func main() {
  fmt.Println(mod10(58))
}
```

Run the program using the following command in your terminal:
```shell
go run main.go
```
You should see the number, `8` in your terminal.

### Extract first digit

The first digit of a two-digit number can be extracted by dividing the number by 10. If you divide a two-digit integer by 10 the answer is always the first digit of the integer.

```
num / 10 --> first digit
```

In integer division there are no decimal points and Go programming language ignores the remainder, hence we can confidently get the first digit simply by dividing the number by 10.

For example:
```
58/10 = 5
5 is the first digit of 58
```

To test this in Golang, we can create a program that returns the first digit of a number by finding the quotient when the number is divided by 10.

Create a file named `div10.go` to store your code:
```shell
touch div10.go
```

Add the following code to `div10.go`
```go
// Extract first digit, div10.go
package main

import "fmt"

func mod10(num int)int {
  return num/10
}

func main() {
  fmt.Println(div10(58))
}
```

Run the program:
```shell
go run main.go
```

You should see the number, `5` in your terminal.

### Sum digits

We have found a way to extract the last digit of an integer. We have found a way to extract the first digit of an integer. Now, we can add them to get the sum programmatically.

The formula for the sum of the digits of a two-digit integer, `num` can be expressed as follows:

```
sum = num%10 + num/10
```

Where:
```
num%10 represents the last digit
num/10 represents the first digit
```

For example, the sum of the digits for `58` is:
```
58 --> 58%10 + 58/10 = 8 + 5 = 13
```

### Code

Let's test out what we have discovered in a program that returns the sum of a two-digit number.

Create a file named `sum2digits.go` to store your code:
```sh
touch sum2digits.go
```

Add the following code to `sum2digits.go`:
```go
// Sum two digit numbers, sum2digits.go
package main

import "fmt"

func sum2digits(num int)int {
  return num%10 + num/10
}

func main() {
  fmt.Println(sum2digits(58))
}
```

Run the program:
```shell
go run sum2digits.go
```

You should see the number `13` as output in your terminal.

### Algorithm 

So far the pattern derived from summing the digits of two-digit numbers is this formula:

```plaintext
sum = num%10 + num/10
```

Of course the final formula will not look like this, but it is helpful in determining what the final formula for summing the digits of any integer will look like.

## Three Digit numbers

<!-- Show illustration of first digit, second digit and last digit to make things clear -->

Let's start by showing a 3 digit number.

For three digit numbers, the last digit of a number is the rightmost digit of the number. The first digit is the leftmost digit of the number. The second digit is the middle digit.

```plaintext
       3      8       5
       ↑      ↑       ↑
    first   second   last 
    digit   digit    digit
```

The formula for finding the sum of a three digit integer involves extracting the digits first then finding the sum. The extra step is extracting the second digit.

- Algorithm
  - Extract last digit
  - Extract second digit
  - Extract first digit
  - Sum the digits

### Extract last digit

For extracting the last digit, we will use the same method we used for extracting the last digit in 2-digit numbers:

```
num % 10 --> last digit
```

For example:

```
273 % 10 = 3
```

### Extract second digit 

For extracting the second digit of a 3-digit number, we first have to remove the last digit.

If we divide a 3-digit number by 10 the result is a two-digit number. The last digit disappears and the second digit becomes the last digit of the number.

<!-- Put an illustration showing this. Maybe 385/10. `5` gets poped off. Then show the result `38`

Style: Font Arial, Color: Black
 -->

```
num / 10 --> result is a two-digit number with the last digit absent, second digit becomes last digit of number.
```

For example:
```
273 / 10 = 27
3 is removed. The middle digit 7 becomes the last digit of the result.
```

To extract the second digit, find the modulo 10 of the result. The complete formula for finding the second digit of a three-digit number then becomes:

```
num / 10 % 10 --> second digit
```

For example:
```
273 / 10 = 27
27 % 10 = 7

or 273 / 10 % 10 = 7
```

### Extract first digit 

For extracting the first digit of a 3-digit number, we divide the 3-digit number by `100`. The result is the first digit of the number.

We can express it like this:
```
num / 100 --> first digit
```

For example:
```
273/100 = 2
```

### Sum digits

We have found a way to extract the last digit, first digit, and second digit of an integer. Now, we can add them to get the sum programmatically.

The formula for the sum of the digits of a three-digit integer, `num` can be expressed as follows:

```
sum = num%10 + num/10%10 + num/100
```

Where:
```
num%10 represents the last digit
num/10%10 represents the second digit
num/100 represents the first digit
```

For example, the sum of the digits for `273` is:
```
273 --> 273%10 + 273/10%10 + 273/100
273 --> 3 + 7 + 2 = 12
```

### Code 

Let's test out what we have discovered in a program that returns the sum of a two-digit number.

Create a file named `sum3digits.go` to store your code:
```sh
touch sum3digits.go
```

Add the following code to `sum3digits.go`
```go
// Sum three digit numbers, sum3digits.go
package main

import "fmt"
 
func sumdigits(num int)int {
  return num%10 + num/10%10 + num/100
}

func main() {
  fmt.Println(sumdigits(273))
}
```

Run the program:
```sh
go run main.go
```

You should see the number `13` as output in your terminal.

### Algorithm 

The formula for finding the sum of the digits of a three-digit number is:

```
sum = num%10 + num/10%10 + num/100
```

The formula for finding the sum of the digits of a two-digit number is:

```
sum = num%10 + num/10
```

The only thing similar is that finding the last digit `num%10` is the same for both types of numbers.

Another interesting discovery is that the formula for three-digit numbers works to find the sum of digits for two-digit numbers and one-digit numbers as well.

Here is an example to illustrate the discovery:
```
Here we are using the three-digit formula to find the sum of digits for a two-digit number, `75`:

75 --> 75%10 + 75/10%10 + 75/100
 75 --> 5 + 7 + 0 = 12   
```

```
Here we are using the three-digit formula to find the sum of digits for a one-digit number, `8`:

8 --> 8%10 + 8/10%10 + 8/100
8 --> 8 + 0 + 0 = 8  
```

Therefore the formula to find the sum for three-digit numbers works to find the sum for one-digit numbers and two-digit numbers as well.

Probably if we keep increasing the digits of a number and test to find the formula that gives the sum of the digits, we may discover that the formula for numbers with higher digits can work for numbers with less digits as well. This means we may end up just having to use one formula to sum the digits of an integer instead of multiple formulae for each number of digits. Thus we may just need to find the formula for finding the sum of digits of a 10-digit number (highest value of an integer) and this will formula will work for all other integers.

To proceed with caution, we will first test what finding the sum of a four-digit number produces in the next section. If the formula for the sum of a four-digit number works for three-digit, two-digit, and one-digit numbers as well then we can test out the ten-digit integer sum of digits formula.

## Four Digit numbers

<!-- Show illustration of first digit, second digit, third digit and last digit to make things clear -->

Let's start by showing a four-digit number.

For four-digit numbers, the last digit of a number is the rightmost digit of the number. The first digit is the leftmost digit of the number. The second digit is the digit next to the first digit. The third digit is the digit next to the last digit. As seen here:

```plaintext
       3      8     4     5
       ↑      ↑     ↑     ↑
    first   second  third last 
    digit   digit   digit digit
```

The formula for finding the sum of a four-digit integer involves extracting the digits first then finding the sum. The extra step is extracting the third digit.

- Algorithm
  - Extract last digit
  - Extract third digit 
  - Extract second digit
  - Extract first digit
  - Sum the digits

### Extract last digit 

For extracting the last digit, we will use the same method we used for extracting the last digit in 2-digit numbers:
 
```
num % 10 --> last digit
```

For example:

```
1469 % 10 = 9
```

### Extract third digit

For extracting the third digit of a four-digit number, we first have to remove the last digit.

If we divide a four-digit number by 10 the result is a three-digit number. The last digit disappears and the third digit becomes the last digit of the new three-digit number.

<!-- Put an illustration showing this. Maybe 3854/10. `4` gets poped off. Then show the result `385`

Style: Font Arial, Color: Black
-->

```
num/10 --> result is a three digit number with the last digit being the third digit of `num`
num/10%10 --> third digit
```

For example:
```
1469/10 = 146
146 % 10 = 6

or

1469/10%10 = 6
```

### Extract second digit

To extract the second digit of a four-digit number, we first remove the last two digits of the number.

We do this by dividing the four-digit number by 100. The result is a two-digit number.

<!-- Put an illustration showing this. Maybe 3854/100. `54` gets popped off. Then show the result `38`

Style - Font: Arial, Color: Black
-->

```
num/100 --> result is a two digit number with the last digit being the second digit of `num`
```

To extract the second digit, find the modulo 10 of the result. The complete formula for finding the second digit of a four-digit number then becomes:

```
num/100%10
```

For example:
```
1469/100 = 14
14 % 10 = 4
```  

### Extract first digit 

To extract the first digit of a four-digit number, we will divide the number by 1000.

Like so:
```
num / 1000 --> first digit
```

For example:
```
1469/1000 = 1
```

### Sum digits

We have found a way to extract the last, third, second, and first digit of a four-digit integer. Now, we can add them to get the sum programmatically.

The formula for the sum of the digits of a four-digit integer, `num` can be expressed as follows:
```
sum = num%10 + num/10%10 + num/100%10 + num/1000
```

For example:
```
1469 --> 1469%10 + 1469/10%10 + 1469/100%10 + 1469/1000
1469 --> 9 + 6 + 4 + 1 = 20
```

### Code 

Let's test out what we have discovered in a program that returns the sum of a four-digit number.

Create a file named `sum4digits.go` to store your code:
```sh
touch sum4digits.go
```

```go
// Sum four digit numbers, sum4digits.go
package main

import "fmt"

func sumdigits(num int) int {
  return num%10 + num/10%10 + num/100%10 + num/1000
}

func main() {
  fmt.Println(sumdigits(1469))
}
```

Run the program:
```sh
go run sum4digits.go
```

You should see the number `20` as output in your terminal.

### Algorithm

The formula for finding the sum of the digits of a four-digit number is:
```
sum = num%10 + num/10%10 + num/100%10 + num/1000
```

The formula for finding the sum of the digits of a three-digit number is:
```
sum = num%10 + num/10%10 + num/100
```

The formula for finding the sum of the digits of a two-digit number is:
```
sum = num%10 + num/10
```

The only thing similar for all is that finding the last digit `num%10` is the same for both types of numbers.

Finding the second from last digit, ` num/10%10` for the three-digit integer and four-digit integer is the same as well.

As predicted the formula for four-digit numbers works to find the sum of digits for three-digit numbers, two-digit numbers and one-digit numbers as well.

Here is an example to illustrate this:
```
Here we are using the four-digit formula to find the sum of digits for a three-digit number, `375`:

sum --> num%10 + num/10%10 + num/100%10 + num/1000
375 --> 375%10 + 375/10%10 + 375/100%10 + 375/1000
375 --> 5 + 7 + 3 + 0 = 15 
```

```
Here we are using the four-digit formula to find the sum of digits for a two-digit number, `36`:

36 --> 36%10 + 36/10%10 + 36/100%10 + 36/1000
36 --> 6 + 3 + 0 + 0 = 9
```

You can confirm this by updating `sum4digits.go` with the following code to test output

Therefore the formula to find the sum for four-digit numbers works to find the sum for one-digit numbers, two-digit numbers, and three-digit numbers as well.

## Five Digit Numbers to Ten Digit Numbers

### Pattern

2 Digit Number
```
sum = num%10 + num/10
```

3 Digit Number
```
sum = num%10 + num/10%10 + num/100
```

4 Digit Number
```
sum = num%10 + num/10%10 + num/100%10 + num/1000
```

Any digit other than first and last digit is found by dividing the number by a multiple of 10. The result is then modulused by 10 to give the digit

5 Digit Number
```
sum = num%10 + 
           num/10%10 + 
           num/100%10 + 
           num/1000%10 +
           num/10000
```

6 Digit Number
```
sum = num%10 + 
           num/10%10 + 
           num/100%10 + 
           num/1000%10 +
           num/10000%10 +
           num/100000
```

7 Digit Number
```
sum = num%10 + 
           num/10%10 + 
           num/100%10 + 
           num/1000%10 +
           num/10000%10 +
           num/100000%10 +
           num/1000000
```

8 Digit Number
```
sum = num%10 + 
           num/10%10 + 
           num/100%10 + 
           num/1000%10 +
           num/10000%10 +
           num/100000%10 +
           num/1000000%10 +
           num/10000000
```

9 Digit Number
```
sum = num%10 + 
           num/10%10 + 
           num/100%10 + 
           num/1000%10 +
           num/10000%10 +
           num/100000%10 +
           num/1000000%10 +
           num/10000000%10 +
           num/100000000
```

10 Digit Number
```
sum = num%10 + 
           num/10%10 + 
           num/100%10 + 
           num/1000%10 +
           num/10000%10 +
           num/100000%10 +
           num/1000000%10 +
           num/10000000%10 +
           num/100000000%10 +
           num/1000000000
```

By inspection, all integers can be thought of as 10 digit number. This means the formula for summing 10 digit numbers can work to sum other integers. 

This means we only need to use one formula for the algorithm to sum the digits of an integer. No need to check the number of digits in the integer using a conditional like `if` or `switch`

For example, the number `38` can be written as `0000000038`

```
sumdigits(38)
= 38%10 +
   38/10%10 +
   38/100%10 +
   38/1000%10 +
   38/10000%10 +
   38/100000%10 +
   38/1000000%10 +
   38/10000000%10 +
   38/100000000%10 +
   38/1000000000

= 8 + 3 + 0 + 0 + 0 + 0 + 0 + 0 + 0 + 0 = 11
```

Thus the code becomes:

```go
package main

import "fmt"

func sumDigits(num int) int {
  var sum int
  sum = num%10 + 
             num/10%10 + 
             num/100%10 + 
             num/1000%10 +
             num/10000%10 +
             num/100000%10 +
             num/1000000%10 +
             num/10000000%10 +
             num/100000000%10 +
             num/1000000000
  return sum
}

func main() {
  fmt.Println(sumDigits(7855))
}
```

## Discoveries

The sum of the digits of an integer can never exceed a 2 digit number.