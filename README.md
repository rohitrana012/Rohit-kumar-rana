import java.util.*;
class Flight {
    String id;
    String from;
    String to;
    int seats;

    public Flight(String id, String from, String to, int seats) {
        this.id = id;
        this.from = from;
        this.to = to;
        this.seats = seats;
    }

    public void display() {
        System.out.println("Flight ID: " + id + " | From: " + from + " | To: " + to + " | Seats Left: " + seats);
    }
}

class Booking {
    String name;
    String flightId;

    public Booking(String name, String flightId) {
        this.name = name;
        this.flightId = flightId;
    }
}

public class AirlineReservationSystem {
    static Scanner scanner = new Scanner(System.in);
    static List<Flight> flights = new ArrayList<>();
    static List<Booking> bookings = new ArrayList<>();

    public static void main(String[] args) {
        while (true) {
            System.out.println("\n--- Airline Reservation System ---");
            System.out.println("1. View Flights");
            System.out.println("2. Book Ticket");
            //System.out.println("3. Ticket Prize");
            System.out.println("3. Cancel Booking");
            System.out.println("4. View My Bookings");
            System.out.println("5. Admin: Add Flight");
            System.out.println("6. Exit");
            System.out.print("Choose an option: ");
            int choice = scanner.nextInt(); scanner.nextLine();

            switch (choice) 
            {
                case 1 -> viewFlights();
                case 2 -> bookTicket();
                //case 3 -> ticket Prize();
                case 3 -> cancelBooking();
                case 4 -> viewMyBookings();
                case 5 -> addFlight();
                case 6 -> {
                    System.out.println("Thank you for using the system.");
                    return;
                }
                default -> System.out.println("Invalid choice.");
            }
        }
    }

    static void viewFlights() {
        if (flights.isEmpty()) {
            System.out.println("No flights available.");
            return;
        }
        for (Flight f : flights) {
            f.display();
        }
    }

    static void bookTicket() {
        System.out.print("Enter your name: ");
        String name = scanner.nextLine();
        viewFlights();
        System.out.print("Enter Flight ID to book: ");
        String flightId = scanner.nextLine();

        for (Flight flight : flights) {
            if (flight.id.equalsIgnoreCase(flightId)) {
                if (flight.seats > 0) {
                    flight.seats--;
                    bookings.add(new Booking(name, flightId));
                    System.out.println("Ticket booked successfully.");
                    return;
                } else {
                    System.out.println("No seats available.");
                    return;
                }
            }
        }
        System.out.println("Flight not found.");
    }

    static void cancelBooking() {
        System.out.print("Enter your name: ");
        String name = scanner.nextLine();
        boolean found = false;

        Iterator<Booking> iterator = bookings.iterator();
        while (iterator.hasNext()) {
            Booking b = iterator.next();
            if (b.name.equalsIgnoreCase(name)) {
                for (Flight f : flights) {
                    if (f.id.equalsIgnoreCase(b.flightId)) {
                        f.seats++;
                    }
                }
                iterator.remove();
                found = true;
                System.out.println("Booking canceled.");
                break;
            }
        }
        if (!found) {
            System.out.println("No booking found under that name.");
        }
    }

    static void viewMyBookings() {
        System.out.print("Enter your name: ");
        String name = scanner.nextLine();
        boolean found = false;
        for (Booking b : bookings) {
            if (b.name.equalsIgnoreCase(name)) {
                System.out.println("Flight ID: " + b.flightId);
                found = true;
            }
        }
        if (!found) {
            System.out.println("No bookings found.");
        }
    }

    static void addFlight() {
        System.out.print("Enter flight ID: ");
        String id = scanner.nextLine();
        System.out.print("From: ");
        String from = scanner.nextLine();
        System.out.print("To: ");
        String to = scanner.nextLine();
        System.out.print("Seats: ");
        int seats = scanner.nextInt(); scanner.nextLine();

        flights.add(new Flight(id, from, to, seats));
        System.out.println("Flight added successfully.");
    }
}
