# java-labsheet-8
java

import java.util.ArrayList;
import java.util.Scanner;

public class Main {

    // Q1. Generic Box
    static class Box<T> {
        T value;

        Box(T value) {
            this.value = value;
        }

        void display() {
            System.out.println("Box Value: " + value);
        }
    }

    // Q2. Generic Result
    static class Result<T> {
        T marks;

        Result(T marks) {
            this.marks = marks;
        }

        void display() {
            System.out.println("Marks: " + marks);
        }
    }

    // Q3. Generic Student
    static class Student<T> {
        T studentId;

        Student(T studentId) {
            this.studentId = studentId;
        }

        void display() {
            System.out.println("Student ID: " + studentId);
        }
    }

    // Q4. Generic Pair
    static class Pair<T, U> {
        T first;
        U second;

        Pair(T first, U second) {
            this.first = first;
            this.second = second;
        }

        void display() {
            System.out.println("Employee ID: " + first);
            System.out.println("Employee Name: " + second);
        }
    }

    // Q5. Product Pair
    static class Product<T, U> {
        T productId;
        U price;

        Product(T productId, U price) {
            this.productId = productId;
            this.price = price;
        }

        void display() {
            System.out.println("Product ID: " + productId
                    + ", Price: " + price);
        }
    }

    // Q6. Generic Employee
    static class Employee<T, U> {
        T employeeId;
        U employeeName;

        Employee(T employeeId, U employeeName) {
            this.employeeId = employeeId;
            this.employeeName = employeeName;
        }

        void display() {
            System.out.println("Employee ID: " + employeeId);
            System.out.println("Employee Name: " + employeeName);
        }
    }

    // Q7. Generic Method
    static <T> void display(T value) {
        System.out.println("Value: " + value);
    }

    // Q8. Generic Method for Three Values
    static <T> void displayThree(T a, T b, T c) {
        System.out.println(a + " " + b + " " + c);
    }

    // Q12. Generic Container
    static class Container<T> {
        T value;

        void add(T value) {
            this.value = value;
        }

        T get() {
            return value;
        }
    }

    // Q13. Generic Class with Three Parameters
    static class GenericStudent<T, U, V> {
        T id;
        U name;
        V marks;

        GenericStudent(T id, U name, V marks) {
            this.id = id;
            this.name = name;
            this.marks = marks;
        }

        void display() {
            System.out.println("ID: " + id
                    + ", Name: " + name
                    + ", Marks: " + marks);
        }
    }

    // Q14. Generic Method and ArrayList
    static <T> void displayList(ArrayList<T> list) {
        for (T item : list) {
            System.out.println(item);
        }
    }

    // Q15. Mini Student Management
    static class ManagedStudent<T, U, V> {
        T id;
        U name;
        V marks;

        ManagedStudent(T id, U name, V marks) {
            this.id = id;
            this.name = name;
            this.marks = marks;
        }

        void display() {
            System.out.println("ID: " + id
                    + ", Name: " + name
                    + ", Marks: " + marks);
        }
    }

    public static void main(String[] args) {

        // Q1. Generic Box
        System.out.println("\n===== Q1. Generic Box =====");

        Box<Integer> b1 = new Box<>(100);
        Box<String> b2 = new Box<>("Hello Java");
        Box<Double> b3 = new Box<>(99.5);

        b1.display();
        b2.display();
        b3.display();


        // Q2. Generic Result
        System.out.println("\n===== Q2. Generic Result =====");

        Result<Integer> r1 = new Result<>(85);
        Result<Double> r2 = new Result<>(89.5);

        r1.display();
        r2.display();


        // Q3. Generic Student
        System.out.println("\n===== Q3. Generic Student =====");

        Student<Integer> s1 = new Student<>(101);
        s1.display();


        // Q4. Generic Pair
        System.out.println("\n===== Q4. Generic Pair =====");

        Pair<Integer, String> p1 =
                new Pair<>(101, "Rahul");

        p1.display();


        // Q5. Product Pair
        System.out.println("\n===== Q5. Product Pair =====");

        Product<Integer, Double> p2 =
                new Product<>(1, 499.99);

        Product<Integer, Double> p3 =
                new Product<>(2, 799.50);

        Product<Integer, Double> p4 =
                new Product<>(3, 999.00);

        p2.display();
        p3.display();
        p4.display();


        // Q6. Generic Employee
        System.out.println("\n===== Q6. Generic Employee =====");

        Employee<Integer, String> e1 =
                new Employee<>(101, "Amit");

        e1.display();


        // Q7. Generic Method
        System.out.println("\n===== Q7. Generic Method =====");

        display(100);
        display(99.5);
        display("Java");
        display('A');


        // Q8. Generic Method for Three Values
        System.out.println("\n===== Q8. Three Values =====");

        displayThree(10, 20, 30);
        displayThree("Java", "Python", "C++");
        displayThree(10.5, 20.5, 30.5);


        // Q9. Generic ArrayList
        System.out.println("\n===== Q9. Generic ArrayList =====");

        ArrayList<Integer> numbers = new ArrayList<>();

        for (int i = 1; i <= 10; i++) {
            numbers.add(i * 10);
        }

        for (int num : numbers) {
            System.out.println(num);
        }


        // Q10. Generic String List
        System.out.println("\n===== Q10. Generic String List =====");

        ArrayList<String> names = new ArrayList<>();

        names.add("Rahul");
        names.add("Amit");
        names.add("Rohan");
        names.add("Neha");
        names.add("Priya");

        System.out.println("Original List: " + names);

        System.out.println("Get: " + names.get(0));

        names.set(1, "Vikas");
        System.out.println("After Set: " + names);

        names.remove("Rohan");
        System.out.println("After Remove: " + names);

        System.out.println("Size: " + names.size());


        // Q11. Search in Generic List
        System.out.println("\n===== Q11. Search in Generic List =====");

        ArrayList<Integer> list = new ArrayList<>();

        for (int i = 1; i <= 10; i++) {
            list.add(i * 5);
        }

        Scanner sc = new Scanner(System.in);

        System.out.println("Numbers: " + list);
        System.out.print("Enter number to search: ");

        int search = sc.nextInt();

        if (list.contains(search)) {
            System.out.println("Number Found!");
        } else {
            System.out.println("Number Not Found!");
        }


        // Q12. Generic Container
        System.out.println("\n===== Q12. Generic Container =====");

        Container<Integer> c1 = new Container<>();
        c1.add(100);
        System.out.println("Integer: " + c1.get());

        Container<String> c2 = new Container<>();
        c2.add("Hello");
        System.out.println("String: " + c2.get());

        Container<Double> c3 = new Container<>();
        c3.add(99.99);
        System.out.println("Double: " + c3.get());


        // Q13. Generic Class with Three Parameters
        System.out.println("\n===== Q13. Three Parameters =====");

        GenericStudent<Integer, String, Double> gs1 =
                new GenericStudent<>(101, "Rahul", 85.5);

        GenericStudent<Integer, String, Double> gs2 =
                new GenericStudent<>(102, "Amit", 90.0);

        GenericStudent<Integer, String, Double> gs3 =
                new GenericStudent<>(103, "Neha", 95.5);

        gs1.display();
        gs2.display();
        gs3.display();


        // Q14. Generic Method and ArrayList
        System.out.println("\n===== Q14. Generic List Method =====");

        ArrayList<Integer> intList = new ArrayList<>();

        intList.add(10);
        intList.add(20);
        intList.add(30);

        System.out.println("Integer List:");
        displayList(intList);

        ArrayList<String> strList = new ArrayList<>();

        strList.add("Java");
        strList.add("Python");
        strList.add("C++");

        System.out.println("String List:");
        displayList(strList);


        // Q15. Mini Generic Student Management
        System.out.println("\n===== Q15. Student Management =====");

        ArrayList<ManagedStudent<Integer, String, Double>>
                students = new ArrayList<>();

        students.add(new ManagedStudent<>(101, "Rahul", 85.5));
        students.add(new ManagedStudent<>(102, "Amit", 90.0));
        students.add(new ManagedStudent<>(103, "Neha", 95.5));
        students.add(new ManagedStudent<>(104, "Rohan", 78.5));
        students.add(new ManagedStudent<>(105, "Priya", 88.0));

        // Display all students
        System.out.println("\nAll Students:");

        for (ManagedStudent<Integer, String, Double> student
                : students) {
            student.display();
        }

        // Search student by ID
        System.out.println("\nSearch Student:");

        System.out.print("Enter Student ID: ");

        int id = sc.nextInt();

        boolean found = false;

        for (ManagedStudent<Integer, String, Double> student
                : students) {

            if (student.id.equals(id)) {
                System.out.println("Student Found:");
                student.display();
                found = true;
                break;
            }
        }

        if (!found) {
            System.out.println("Student Not Found!");
        }

        // Total Students
        System.out.println("\nTotal Students: " + students.size());

        // get() demonstration
        System.out.println("\nFirst Student:");

        students.get(0).display();

        // contains() demonstration
        System.out.println("\nContains Demonstration:");

        System.out.println("Student ID 101 exists: "
                + students.contains(students.get(0)));

        System.out.println("\nProgram Completed!");

        sc.close();
    }
}
