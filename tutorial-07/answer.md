# Tutorial 07 — Answers

## Question 1

### (a) Store ten random integers within 0 to 1000 to a text file named `integer.txt`.

```java
import java.io.PrintWriter;
import java.io.FileOutputStream;
import java.io.IOException;

public class Main {
    public static void main(String[] args) throws IOException {
        PrintWriter out = new PrintWriter(new FileOutputStream("integer.txt"));

        for (int i = 0; i < 10; i++) {
            int number = (int) (Math.random() * 1001);
            out.println(number);
        }

        out.close();
    }
}
```

### (b) Read from the text file generated in (a). Display all the integers and the largest integer.

```java
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) throws FileNotFoundException {
        Scanner in = new Scanner(new FileInputStream("integer.txt"));

        int largest = Integer.MIN_VALUE;

        while (in.hasNextInt()) {
            int number = in.nextInt();
            System.out.println(number);

            if (number > largest) {
                largest = number;
            }
        }

        System.out.println("Largest integer: " + largest);
        in.close();
    }
}
```

### (c) Store ten random integers within 0 to 1000 to a binary file named `integer.dat`.

```java
import java.io.DataOutputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class Main {
    public static void main(String[] args) throws IOException {
        DataOutputStream out = new DataOutputStream(
            new FileOutputStream("integer.dat"));

        for (int i = 0; i < 10; i++) {
            int number = (int) (Math.random() * 1001);
            out.writeInt(number);
        }

        out.close();
    }
}
```

### (d) Read from the binary file generated in (c). Display all the integers and the average.

```java
import java.io.DataInputStream;
import java.io.FileInputStream;
import java.io.IOException;

public class Main {
    public static void main(String[] args) throws IOException {
        DataInputStream in = new DataInputStream(
            new FileInputStream("integer.dat"));

        int sum = 0;

        for (int i = 0; i < 10; i++) {
            int number = in.readInt();
            System.out.println(number);
            sum += number;
        }

        double average = sum / 10.0;
        System.out.println("Average: " + average);

        in.close();
    }
}
```

## Question 2

### (a)

```java
PrintWriter out = new PrintWriter(
    new FileOutputStream("d:\\data\\matrix.txt"));
```

### (b)

The given statements are valid, assuming the required imports are included. No correction is needed.

```java
try {
    PrintWriter out = new PrintWriter(new FileOutputStream("data.txt"));
    out.close();
} catch (FileNotFoundException e) {
    System.out.println("Problem with file output");
}
```

### (c)

```java
int num;
DataInputStream a = new DataInputStream(
    new FileInputStream("data.dat"));

num = a.readInt();
a.close();
```

### (d)

```java
ObjectOutputStream o = new ObjectOutputStream(
    new FileOutputStream("data.dat"));

o.writeChar('A');
o.close();
```

## Question 3

```java
import java.io.PrintWriter;
import java.io.FileOutputStream;
import java.io.FileInputStream;
import java.io.IOException;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) throws IOException {
        Scanner input = new Scanner(System.in);

        System.out.print("Enter a sentence: ");
        String sentence = input.nextLine();

        // Convert each character into 8-bit binary and write to the file.
        PrintWriter out = new PrintWriter(new FileOutputStream("data.txt"));

        for (int i = 0; i < sentence.length(); i++) {
            String binary = String.format("%8s",
                Integer.toBinaryString(sentence.charAt(i))).replace(' ', '0');

            out.print(binary);
        }

        out.close();

        // Read the binary numbers and convert them back into characters.
        Scanner in = new Scanner(new FileInputStream("data.txt"));
        String binaryText = in.nextLine();

        for (int i = 0; i < binaryText.length(); i += 8) {
            String binary = binaryText.substring(i, i + 8);
            int ascii = Integer.parseInt(binary, 2);
            System.out.print((char) ascii);
        }

        in.close();
        input.close();
    }
}
```
