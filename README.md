# ATM-Machine-Simulator-in-Java

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Description 📝

This Java project simulates a basic ATM machine, allowing users to perform operations such as viewing their balance, withdrawing funds, depositing funds, and viewing a mini-statement of their transactions. The simulator provides a command-line interface for interacting with the ATM functionalities. It uses a simple authentication method with a predefined ATM number and PIN.

## Table of Contents 📚

1.  [Features](#features)
2.  [Tech Stack](#tech-stack)
3.  [Installation](#installation)
4.  [Usage](#usage)
5.  [How to use](#how-to-use)
6.  [Project Structure](#project-structure)
7.  [Contributing](#contributing)
8.  [License](#license)
9.  [Footer](#footer)

## Features ✨

*   **ATM Simulation**: Simulates basic ATM functionalities like viewing balance, withdrawing, and depositing amounts.
*   **Mini-Statement**: Provides a mini-statement of recent transactions.
*   **User Authentication**: Implements a simple ATM number and PIN-based authentication.

## Tech Stack 💻

*   Java

## Installation ⚙️

No installation required beyond a standard Java development environment (JDK). The code is ready to be compiled and run.

## Usage 🚀

1.  Compile the `AtmMain.java` file.

    ```bash
    javac atm/AtmMain.java
    ```

2.  Run the compiled class.

    ```bash
    java atm.AtmMain
    ```

3.  Enter the ATM number (12345) and PIN (123) when prompted.

4.  Follow the menu options to perform ATM operations.

## How to Use 💡

This ATM simulator mimics the functionalities of a real-world ATM, allowing users to:

*   **Check Balance**: View the available balance in the account.
*   **Withdraw Amount**: Withdraw cash from the account (in multiples of 500).
*   **Deposit Amount**: Deposit cash into the account.
*   **View Mini-Statement**: See a list of recent transactions.

Example:

```
Welcome to ATM Machine!
Enter atm number: 12345
Enter pin: 123
1.View Available Balance
2.Withdraw Amount
3.Deposit amount
4.View MiniStatement
5.exit
Enter choice: 1
Available Balance is: 0.0
```

## Project Structure 📂

```
ATM-Machine-Simulator-in-Java/
├── atm/
│   ├── Atm.java
│   ├── AtmMain.java
│   ├── AtmOperationImpl.java
│   └── AtmOperationInterf.java
└── README.md
```

*   `Atm.java`: Represents the ATM class with balance, deposit, and withdraw functionalities (getters and setters).
*   `AtmMain.java`: The main class that contains the entry point, user authentication, and user interface logic.
*   `AtmOperationImpl.java`: Implements the `AtmOperationInterf` interface, providing the actual implementation for ATM operations like deposit, withdraw, and viewing the mini-statement.
*   `AtmOperationInterf.java`: Defines the interface for ATM operations, outlining the methods that any ATM operation implementation must provide.
*   `README.md`: Documentation file for the project.

## Contributing 🤝

Contributions are welcome! Please follow these steps:

1.  Fork the repository.
2.  Create a new branch for your feature or bug fix.
3.  Commit your changes with descriptive commit messages.
4.  Push your changes to your fork.
5.  Submit a pull request.

## License 📝

This project is licensed under the MIT License - see the [LICENSE](https://opensource.org/licenses/MIT) file for details.

## Footer 🚀

*   Repository Name: ATM-Machine-Simulator-in-Java
*   Repository URL: [https://github.com/Prasad-Arugollu/ATM-Machine-Simulator-in-Java](https://github.com/Prasad-Arugollu/ATM-Machine-Simulator-in-Java)
*   Author: Prasad-Arugollu

Feel free to contribute, fork, like, and star the repository! If you encounter any issues, please report them. Thank you!
