# Static-Keyword-Example-

# 1. Static Variable  ( Shared by all objects of the class )

class Counter {

    static int count = 0;   

    Counter() {
        count++;  
        System.out.println("Object created. Count = " + count);
    }
}

public class Main {

    public static void main(String[] args) {
        new Counter();
        new Counter();
        new Counter();
        new Counter();
        new Counter();
    }
}

Output

Object created. Count = 1

Object created. Count = 2

Object created. Count = 3

Object created. Count = 4

Object created. Count = 5


# 2. Static Method ( called without creating an object )

class MathUtil {

    static int square(int x) { 
        return x * x;
    }
}

public class Main {

    public static void main(String[] args) {
        System.out.println(MathUtil.square(10));
    }
}

Output:

100

# 3. Static Block 

class StaticBlock {

static void display(){

     System.out.println("Display Function");
}

    static {  
         System.out.println("Static Block");
    }
    
}

public class Main {

    public static void main(String[] args) {
        StaticBlock.display();
    }
}

Output:

Static Block

Display Function


# 4. Static + Non-static Example 

class Example {

    static int a = 10;   
    int b = 20;          
    
    static void showStatic() {
        System.out.println("Static a = " + a);
        // System.out.println(b);  we cannot place non-static inside of static 
    }

    void showNonStatic() {
        System.out.println("Static a = " + a);
        System.out.println("Non-static b = " + b);
    }
}

public class Main {

    public static void main(String[] args) {
        Example.showStatic();   // call without object

        Example obj = new Example();
        obj.showNonStatic();    // object required
    }
}

Output:

Static a = 10

Static a = 10

Non-static b = 20

