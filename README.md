# java-cat-1-section-B
a) Java supports object-oriented programming concepts such as classes, objects, attributes, and methods.

Required:

i) Create a class named StudentRecord with the following specifications: (5 Marks)

The class should have three fields: studentID, name, and course to store student details.
It should include a constructor to initialize these fields when an object is created.
Implement a displayInfo method to print the student details.
ii) Create another class named StudentApp with the following specifications: (5 Marks)

Prompt the user to input their student ID, name, and course.
Instantiate a StudentRecord object using the user-provided data.
Call the displayInfo method to display the student's details.

Answer text Question 1
a) Java supports object-oriented programming concepts such as classes, objects, attributes, and methods.

i) Create a class named StudentRecord with the following specifications: (5 Marks)

public class StudentRecord {
    // Fields to store student details
    private String studentID;
    private String name;
    private String course;

    // Constructor to initialize fields
    public StudentRecord(String studentID, String name, String course) {
        this.studentID = studentID;
        this.name = name;
        this.course = course;
    }

    // Method to display student details
    public void displayInfo() {
        System.out.println("Student ID: " + studentID);
        System.out.println("Name: " + name);
        System.out.println("Course: " + course);
    }
}

ii) Create another class named StudentApp with the following specifications: (5 Marks)

import java.util.Scanner;

public class StudentApp {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Prompt user for input
        System.out.print("Enter Student ID: ");
        String studentID = scanner.nextLine();

        System.out.print("Enter Name: ");
        String name = scanner.nextLine();

        System.out.print("Enter Course: ");
        String course = scanner.nextLine();

        // Create StudentRecord object
        StudentRecord student = new StudentRecord(studentID, name, course);

        // Display student details
        System.out.println("\n--- Student Details ---");
        student.displayInfo();

        scanner.close();
    }
}

Question 2
Complete
Marked out of 10
Flag question
Question text
a) Java allows classes to inherit attributes and methods from other classes using the extends keyword.

Required:

i) Create a base class named Vehicle with the following specifications: (8 Marks)

The class should have three fields: brand, model, and year to store vehicle details.
It should include a constructor to initialize these fields when an object is created.
Implement a displayDetails method to print the vehicle details.
ii) Create a subclass named Car that inherits from Vehicle with the following specifications: (5 Marks)

Add an additional field fuelType to store the fuel type of the car.
Include a constructor that initializes all fields, including those from Vehicle.
Override the displayDetails method to also print the fuelType.
iii) Create another class named Showroom with the following specifications: (5 Marks)

Prompt the user to input the brand, model, year, and fuel type of a car.
Instantiate a Car object using the user-provided data.
Call the displayDetails method to display the car's details.

Answer text Question 2
a) Java allows classes to inherit attributes and methods from other classes using the extends keyword.

i) Create a base class named Vehicle with the following specifications: (8 Marks)

public class Vehicle {
    // Fields to store vehicle details
    protected String brand;
    protected String model;
    protected int year;

    // Constructor to initialize fields
    public Vehicle(String brand, String model, int year) {
        this.brand = brand;
        this.model = model;
        this.year = year;
    }

    // Method to display vehicle details
    public void displayDetails() {
        System.out.println("Brand: " + brand);
        System.out.println("Model: " + model);
        System.out.println("Year: " + year);
    }
}

ii) Create a subclass named Car that inherits from Vehicle with the following specifications: (5 Marks)

public class Car extends Vehicle {
    // Additional field for fuel type
    private String fuelType;

    // Constructor to initialize all fields, including those from Vehicle
    public Car(String brand, String model, int year, String fuelType) {
        super(brand, model, year); // Call Vehicle constructor
        this.fuelType = fuelType;
    }

    // Override displayDetails method
    @Override
    public void displayDetails() {
        super.displayDetails(); // Call Vehicle's displayDetails
        System.out.println("Fuel Type: " + fuelType);
    }
}

iii) Create another class named Showroom with the following specifications: (5 Marks)

import java.util.Scanner;

public class Showroom {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Prompt user for input
        System.out.print("Enter Car Brand: ");
        String brand = scanner.nextLine();

        System.out.print("Enter Car Model: ");
        String model = scanner.nextLine();

        System.out.print("Enter Car Year: ");
        int year = scanner.nextInt();
        scanner.nextLine(); // consume newline

        System.out.print("Enter Fuel Type: ");
        String fuelType = scanner.nextLine();

        // Create Car object
        Car car = new Car(brand, model, year, fuelType);

        // Display car details
        System.out.println("\n--- Car Details ---");
        car.displayDetails();

        scanner.close();
    }
}
