# Contact-Management-System
A console app to add, search, update, and delete contacts using an ArrayList of Contact objects, with file persistence.
# Contact Management System

A console-based contact management application in Java using Collections and file persistence.

## Features
- Add, search, update, and delete contacts
- List all saved contacts
- Data persists in `contacts.txt` between sessions

## Technologies Used
- Java (ArrayList, File I/O, Scanner)

## Project Structure
import java.io.*;
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

public class ContactManagementSystem {

    private static final String FILE_NAME = "contacts.txt";
    private static List<Contact> contacts = new ArrayList<>();

    public static void main(String[] args) {
        loadContacts();
        Scanner scanner = new Scanner(System.in);
        boolean running = true;

        while (running) {
            printMenu();
            String choice = scanner.nextLine().trim();

            switch (choice) {
                case "1": addContact(scanner); break;
                case "2": listContacts(); break;
                case "3": searchContact(scanner); break;
                case "4": updateContact(scanner); break;
                case "5": deleteContact(scanner); break;
                case "6":
                    saveContacts();
                    System.out.println("Contacts saved. Goodbye!");
                    running = false;
                    break;
                default: System.out.println("Invalid choice.");
            }
        }
        scanner.close();
    }

    private static void printMenu() {
        System.out.println("\n===== Contact Management System =====");
        System.out.println("1. Add Contact");
        System.out.println("2. List Contacts");
        System.out.println("3. Search Contact");
        System.out.println("4. Update Contact");
        System.out.println("5. Delete Contact");
        System.out.println("6. Save & Exit");
        System.out.print("Enter your choice: ");
    }

    private static void addContact(Scanner scanner) {
        System.out.print("Enter name: ");
        String name = scanner.nextLine().trim();
        System.out.print("Enter phone number: ");
        String phone = scanner.nextLine().trim();
        System.out.print("Enter email: ");
        String email = scanner.nextLine().trim();

        contacts.add(new Contact(name, phone, email));
        System.out.println("Contact added.");
    }

    private static void listContacts() {
        if (contacts.isEmpty()) {
            System.out.println("No contacts saved.");
            return;
        }
        System.out.println("\n--- Contact List ---");
        for (int i = 0; i < contacts.size(); i++) {
            System.out.println((i + 1) + ". " + contacts.get(i));
        }
    }

    private static void searchContact(Scanner scanner) {
        System.out.print("Enter name to search: ");
        String query = scanner.nextLine().trim().toLowerCase();
        boolean found = false;
        for (Contact c : contacts) {
            if (c.getName().toLowerCase().contains(query)) {
                System.out.println(c);
                found = true;
            }
        }
        if (!found) System.out.println("No matching contact found.");
    }

    private static void updateContact(Scanner scanner) {
        listContacts();
        if (contacts.isEmpty()) return;
        System.out.print("Enter contact number to update: ");
        int index = readValidIndex(scanner);
        if (index == -1) return;

        Contact c = contacts.get(index);
        System.out.print("Enter new phone number (leave blank to keep '" + c.getPhone() + "'): ");
        String phone = scanner.nextLine().trim();
        if (!phone.isEmpty()) c.setPhone(phone);

        System.out.print("Enter new email (leave blank to keep '" + c.getEmail() + "'): ");
        String email = scanner.nextLine().trim();
        if (!email.isEmpty()) c.setEmail(email);

        System.out.println("Contact updated.");
    }

    private static void deleteContact(Scanner scanner) {
        listContacts();
        if (contacts.isEmpty()) return;
        System.out.print("Enter contact number to delete: ");
        int index = readValidIndex(scanner);
        if (index != -1) {
            contacts.remove(index);
            System.out.println("Contact deleted.");
        }
    }

    private static int readValidIndex(Scanner scanner) {
        try {
            int num = Integer.parseInt(scanner.nextLine().trim());
            if (num < 1 || num > contacts.size()) {
                System.out.println("Invalid contact number.");
                return -1;
            }
            return num - 1;
        } catch (NumberFormatException e) {
            System.out.println("Please enter a valid number.");
            return -1;
        }
    }

    private static void loadContacts() {
        File file = new File(FILE_NAME);
        if (!file.exists()) return;

        try (BufferedReader reader = new BufferedReader(new FileReader(file))) {
            String line;
            while ((line = reader.readLine()) != null) {
                String[] parts = line.split("\\|", 3);
                if (parts.length == 3) {
                    contacts.add(new Contact(parts[0], parts[1], parts[2]));
                }
            }
        } catch (IOException e) {
            System.out.println("Could not load contacts: " + e.getMessage());
        }
    }

    private static void saveContacts() {
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(FILE_NAME))) {
            for (Contact c : contacts) {
                writer.write(c.getName() + "|" + c.getPhone() + "|" + c.getEmail());
                writer.newLine();
            }
        } catch (IOException e) {
            System.out.println("Could not save contacts: " + e.getMessage());
        }
    }

    static class Contact {
        private String name;
        private String phone;
        private String email;

        public Contact(String name, String phone, String email) {
            this.name = name;
            this.phone = phone;
            this.email = email;
        }

        public String getName() { return name; }
        public String getPhone() { return phone; }
        public String getEmail() { return email; }
        public void setPhone(String phone) { this.phone = phone; }
        public void setEmail(String email) { this.email = email; }

        @Override
        public String toString() {
            return name + " | " + phone + " | " + email;
        }
    }
}
