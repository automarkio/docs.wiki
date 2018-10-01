# Solving and testing your program locally

Let's take as an example the [`sum of 2 numbers`](http://app.automark.io/problems/140) program. refer to the section bellow to see how to perform input/output operations in the language of your choice. Let's say you were solving this problem in `Python 3`. It could be a good idea to write your program and test it locally before submitting the solution to the system for marking. So, you can launch your favourite editor or [IDE](https://en.wikipedia.org/wiki/Integrated_development_environment) and type in the code which you think is the answer. Once you have that, you can compile and run your program locally. You can test the program with the sample inputs (enter them via your keyboard) and make sure that the program outputs the correct output:

![](https://s3-eu-west-1.amazonaws.com/automarkio-public/docs/images/Screen+Shot+2018-10-01+at+19.54.06.png)

Once you are sure that your program produces the desired output you can copy and paste your code into the editor and then click on submit. The judge program will then run your program with the hidden test cases and if all goes well you will see that your program has passed the tests:

![](https://s3-eu-west-1.amazonaws.com/automarkio-public/docs/images/Screen+Shot+2018-10-01+at+19.58.22.png)

# Tips for solving the problem in multiple languages

In auto mark your programs will read input from `Standard input` and print out the answers to `Standard output` in the required format. This means that you can write your programs as if you were asking a user to enter the parameters from a console application, and print out the answers  

## C

```c
#include<stdio.h>

int main () {
  int a, b, c;

  scanf("%d", &a);
  scanf("%d", &b);

  c = a + b;

  printf("%d", c);

  return 0;
}
```


## C++

```cpp
#include<iostream>

using namespace std;

int main () {
  int a, b, c;
  cin >> a >> b;
  c = a + b;
  cout << c;
  return 0;
}
```

## Java
```java
import java.util.*;

// Your class needs to be called Main
public class Main {

  // Write your main code in the `main` function
  public static void main(String[] args) {
    // Use a scanner to read from standard input
    Scanner s = new Scanner(System.in);
    int a = s.nextInt();
    int b = s.nextInt();
    int c = a + b;
    System.out.println(c);
  }
}
```

## Python 2 or 3

```python
# Please note the difference between raw_input() and input() in python 2/3
a = int(input())
b = int(input())
c = a + b
print(c)
```
# Dealing with errors

If you see a message such as `compiler error`, `runtime error` or `wrong answer` it means that your answer still has some errors. If it is a compile error, the platform will show you a hint below the editor. If it is a wrong answer, you will be able to see how many of the test cases have passed and how many have not. If it is a runtime error it means that your program crashed while running on the judger side. This could be due to several reasons such as an undefined variable, division by zero, or trying to find the square root of a negative number.

![](https://s3-eu-west-1.amazonaws.com/automarkio-public/docs/images/Screen+Shot+2018-10-01+at+20.03.05.png)