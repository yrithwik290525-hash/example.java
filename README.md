package project;

import java.util.Scanner;

// Student class
class Student {
    int roll;
    int marks;
}

// Node class
class Node {
    Student data;
    Node next;
}

// Custom Linked List class
class StudentLinkedList {
    Node head = null;

    void add(Student s) {
        Node newNode = new Node();
        newNode.data = s;
        newNode.next = null;

        if (head == null) {
            head = newNode;
        } else {
            Node cnode = head;
            while (cnode.next != null) {
                cnode = cnode.next;
            }
            cnode.next = newNode;
        }
    }

    Student removeFirst() {
        if (head == null) {
            return null;
        }
        Student s = head.data;
        head = head.next;
        return s;
    }

    void addFirst(Student s) {
        Node newNode = new Node();
        newNode.data = s;
        newNode.next = head;
        head = newNode;
    }

    void display() {
        if (head == null) {
            System.out.println("No students available.");
            return;
        }

        Node cnode = head;
        System.out.println("Roll\tMarks");
        while (cnode != null) {
            System.out.println(
                cnode.data.roll + "\t" +
                cnode.data.marks
            );
            cnode = cnode.next;
        }
    }

    // Sort by marks (High to Low)
    void sortByMarks() {
        if (head == null) {
            System.out.println("List is empty.");
            return;
        }

        Node current = head;
        Node nextNode;
        Student temp;

        while (current != null) {
            nextNode = current.next;
            while (nextNode != null) {
                if (current.data.marks < nextNode.data.marks) {
                    temp = current.data;
                    current.data = nextNode.data;
                    nextNode.data = temp;
                }
                nextNode = nextNode.next;
            }
            current = current.next;
        }

        System.out.println("Students sorted by marks (High to Low).");
    }

    boolean isEmpty() {
        return head == null;
    }
}

// Custom Stack class
class StudentStack {
    Node top = null;

    void push(Student s) {
        Node newNode = new Node();
        newNode.data = s;
        newNode.next = top;
        top = newNode;
    }

    Student pop() {
        if (top == null) {
            return null;
        }
        Student s = top.data;
        top = top.next;
        return s;
    }

    boolean isEmpty() {
        return top == null;
    }
}

// Custom Queue class
class StudentQueue {
    Node front = null;
    Node rear = null;

    void enqueue(Student s) {
        Node newNode = new Node();
        newNode.data = s;
        newNode.next = null;

        if (rear == null) {
            front = rear = newNode;
        } else {
            rear.next = newNode;
            rear = newNode;
        }
    }

    Student dequeue() {
        if (front == null) {
            return null;
        }
        Student s = front.data;
        front = front.next;

        if (front == null) {
            rear = null;
        }
        return s;
    }

    boolean isEmpty() {
        return front == null;
    }
}

// Main class
public class example {

    static Scanner sc = new Scanner(System.in);

    static StudentLinkedList list = new StudentLinkedList();
    static StudentStack stack = new StudentStack();
    static StudentQueue queue = new StudentQueue();

    public static void main(String[] args) {
        int choice;

        do {
            System.out.println("\n--- STUDENT TASK SCHEDULER ---");
            System.out.println("1. Add Student");
            System.out.println("2. Display Students");
            System.out.println("3. Remove Student");
            System.out.println("4. Undo Remove");
            System.out.println("5. Sort by Marks");
            System.out.println("6. Process Students (Queue)");
            System.out.println("7. Exit");
            System.out.print("Enter your choice: ");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    addStudent();
                    break;
                case 2:
                    list.display();
                    break;
                case 3:
                    removeStudent();
                    break;
                case 4:
                    undoRemove();
                    break;
                case 5:
                    list.sortByMarks();
                    break;
                case 6:
                    processStudents();
                    break;
                case 7:
                    System.out.println("Program Ended.");
                    break;
                default:
                    System.out.println("Invalid choice!");
            }

        } while (choice != 7);
    }

    static void addStudent() {
        Student s = new Student();

        System.out.print("Enter Roll No: ");
        s.roll = sc.nextInt();

        System.out.print("Enter Marks: ");
        s.marks = sc.nextInt();

        list.add(s);
        queue.enqueue(s);

        System.out.println("Student added successfully.");
    }

    static void removeStudent() {
        if (list.isEmpty()) {
            System.out.println("No student to remove.");
            return;
        }

        Student s = list.removeFirst();
        stack.push(s);
        System.out.println("Removed student with Roll No: " + s.roll);
    }

    static void undoRemove() {
        if (stack.isEmpty()) {
            System.out.println("Nothing to undo.");
            return;
        }

        Student s = stack.pop();
        list.addFirst(s);
        System.out.println("Undo successful. Student restored.");
    }

    static void processStudents() {
        if (queue.isEmpty()) {
            System.out.println("No students in queue.");
            return;
        }

        System.out.println("Processing students:");
        while (!queue.isEmpty()) {
            Student s = queue.dequeue();
            System.out.println("Processing Roll No: " + s.roll);
        }
    }
}
