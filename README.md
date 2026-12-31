# Java University Room Booking System — Swing, MVC & JUnit 5

[![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![JUnit](https://img.shields.io/badge/JUnit-5-25A162?logo=junit5&logoColor=white)](https://junit.org/junit5/)
[![License](https://img.shields.io/github/license/AlakhiarovSalekh/University-Room-Booking-Application)](LICENSE)
[![Stars](https://img.shields.io/github/stars/AlakhiarovSalekh/University-Room-Booking-Application?style=social)](https://github.com/AlakhiarovSalekh/University-Room-Booking-Application/stargazers)

A Java room-booking system with both command-line and Swing interfaces. The project uses an MVC-style structure and includes JUnit 4 and 5 tests for the model and booking behavior.

## Features

- Add, remove, and view users
- Add, remove, and view buildings
- Add, remove, and view rooms
- Create and delete room reservations
- Find reservations by booking ID or email
- View booked rooms
- Query room availability by time or time range
- View a room schedule
- Save application data to a file
- Load application data from a file
- CLI and Java Swing interfaces

## Architecture

The application separates models, services, controllers, and views. Core areas include:

- User model/service
- Building model/service
- Room model/service
- Reservation model/service
- Booking controller
- CLI view
- Swing GUI view

## Tech Stack

- Java 17
- Java Swing
- JUnit 4 and 5
- MVC-style application design
- File-based persistence

## Running the Project

Use JDK 17 or later and Bash on Linux or macOS. If you haven't cloned the repository yet, start here.

```bash
git clone https://github.com/AlakhiarovSalekh/University-Room-Booking-Application.git
cd University-Room-Booking-Application
```

Run the remaining steps from the repository root in the same shell. The temporary directory keeps compiled classes and downloaded dependencies out of the checkout.

```bash
out=$(mktemp -d)
find src -name '*.java' ! -path 'src/Tests/*' > "$out/main.txt"
javac --release 17 -encoding UTF-8 -d "$out/main" @"$out/main.txt"
```

### Swing and CLI together

`RBSystem.main` opens Swing first, then starts the console menu using the same booking controller. Run `RBSystem` in IntelliJ IDEA with `src` as the source root, the JUnit dependencies below on the module classpath and Swing UI Designer form compilation enabled. Use the Run console for keyboard input. Plain `javac` does not bind the `.form` files to their Swing fields, so running those class files directly can fail before the menu appears.

### CLI only

For a terminal without a display, use a temporary launcher that calls the CLI directly. Enter `0` to exit.

```bash
cat > "$out/BookingCli.java" <<'JAVA'
import controller.BookingResource;
import service.*;
import view.CLI.CommandLine;

class BookingCli {
    public static void main(String[] args) {
        BookingResource booking = new BookingResource(new UserService(),
                new RoomService(), new ReservationService(), new BuildingService());
        new CommandLine(booking).commandLine();
    }
}
JAVA
java -cp "$out/main" "$out/BookingCli.java"
```

## Testing

Tests under `src/Tests` use both JUnit 5 (`org.junit.jupiter.api.Test`) and JUnit 4 (`org.junit.Test`). The JUnit Platform standalone JAR includes both the Jupiter and Vintage engines. After compiling the application above, run the following without starting either interface.

```bash
junit="$out/junit-platform-console-standalone-1.11.4.jar"
curl -fLsS https://repo.maven.apache.org/maven2/org/junit/platform/junit-platform-console-standalone/1.11.4/junit-platform-console-standalone-1.11.4.jar -o "$junit"
find src/Tests -name '*.java' > "$out/tests.txt"
javac --release 17 -encoding UTF-8 -cp "$out/main:$junit" -d "$out/tests" @"$out/tests.txt"
java -jar "$junit" execute --class-path "$out/main:$out/tests" --scan-class-path --fail-if-no-tests
```

Check the output for both `JUnit Jupiter` and `JUnit Vintage`. Running only Jupiter skips the JUnit 4 service tests.

## Background

This project was developed as coursework for CS5001 Object-Oriented Modelling, Design and Programming and is useful as a compact example of Java OOP, MVC separation, Swing UI development, and test-driven development practices.

## Contributing

Issues and focused pull requests are welcome, particularly for test coverage, documentation, validation, and UI improvements.

> If this project is useful to you, consider starring the repository. It helps you find it again and helps other developers discover the project.

## More Projects by Salekh

- [Marks Manager](https://github.com/AlakhiarovSalekh/Marks-Manager) — Java console/Swing student marks management.
- [Parking Lot System](https://github.com/AlakhiarovSalekh/Parking-Lot-System) — Java OOP system-design project.
- [Food Ordering App](https://github.com/AlakhiarovSalekh/Food-Ordering-App) — Java Swing client-server ordering system.

## Author

**Salekh Alakhiarov** · [GitHub](https://github.com/AlakhiarovSalekh)

## License

MIT — see [LICENSE](LICENSE).
