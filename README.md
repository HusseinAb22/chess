# Multithreaded C++ Chess Engine

<p align="center">
<img src="./img/cpp-logo.png" alt="C++ Logo" width="100" height="100">
<img src="./img/linux-logo.jpg" alt="Linux Logo" width="100" height="100">
</p>

This is a complete C++ chess game featuring a multithreaded AI opponent. The engine uses a thread pool to accelerate move calculations, evaluating potential moves in parallel to determine the optimal strategy more efficiently.

The project is built with modern C++ practices, including custom exception handling, a clear repository structure, and adherence to established coding conventions.

## Features

- **Multithreaded AI**: A configurable thread pool distributes the work of move evaluation across multiple CPU cores for significant performance gains.

- **Minimax Algorithm**: The AI uses a depth-limited minimax algorithm to evaluate board positions and suggest the best possible moves.

- **Robust Exception Handling**: Custom exception classes (`IllegalMoveException`, `BoardStateException`) ensure the application handles errors gracefully without crashing.

- **Thread-Safe Operations**: Employs `std::mutex` and `std::lock_guard` to ensure data integrity and prevent race conditions in a multithreaded context.

- **Performance Benchmarking**: An automatic game mode is included to measure the speedup achieved with varying numbers of threads.

## Core Algorithms

### Minimax Move Suggestion

The AI's logic is powered by a naive, depth-limited minimax algorithm to find the best moves.

1. **Generate Legal Moves**: The engine first identifies every possible legal move for the current player by evaluating all 64 destination squares for each piece.

2. **Score Each Move**: Moves are scored recursively up to a depth of 3 plies (turns). The score is based on material advantage (capturing opponent's pieces) and positional threats.

3. **Prioritize Top Moves**: All generated moves are stored in a priority queue, which is sorted by score. Only the top 5 suggestions are retained to manage complexity. The best 3 are displayed to the player.

### Time Complexity

The algorithm's time complexity is O(M³) at depth 2, where M is the average number of legal moves per position. It does not use alpha-beta pruning, so every possible line is evaluated.

### Example Output

```
Top 3 Suggestions:
e2e4 (15)
d2d4 (12)
f2f4 (10)
```

## Exception Handling

The program uses two custom exception types to manage errors cleanly.

### IllegalMoveException

Thrown when a player attempts an invalid move, such as moving a non-existent piece, moving an opponent's piece, or making an illegal move pattern.

```cpp
try {
    validateMove(move, board, isWhite);
} catch (const IllegalMoveException& e) {
    std::cout << "Error: " << e.what() << std::endl;
}
```

### BoardStateException

Thrown for critical errors that indicate an inconsistent or impossible board state, such as the king being missing.

```cpp
if (kingRow < 0) {
    throw BoardStateException("Critical error: king not found on board");
}
```

## Environment Setup

This project is designed to be built and run on a Linux-based environment.

### Windows

Install WSL 2 with the Ubuntu distribution from the [official Microsoft guide](https://docs.microsoft.com/en-us/windows/wsl/install).

### macOS

Install a virtual machine (like VirtualBox) and run an Ubuntu Server (non-GUI) instance.

### Linux

Ensure you have the essential build tools installed:

```bash
sudo apt update
sudo apt install -y g++ cmake make
```

## How to Build and Run

You can compile and run the project using CMake with the following commands:

```bash
# Create a build directory
mkdir -p build

# Navigate into it
cd build

# Configure the project with CMake
cmake ..

# Compile the source code
make

# Run the executable
./Chess
```

The program will then prompt you to select the search depth and game mode (manual play or automatic benchmarking).

## Coding Practices

This project adheres to the Excellenteam C++ Coding Practices, with key highlights including:

- **Exception Handling**: Using specific exceptions over broad `catch(...)` clauses.

- **Input Validation**: Validating user input at the boundaries to prevent the spread of invalid data.

- **No Magic Numbers**: Using named constants instead of hardcoded values (e.g., `const int MAX_DEPTH = 3;`).

- **Naming Conventions**:
  - PascalCase for class names (`class ThreadPool`).
  - camelCase for variables and functions (`int calculateScore()`).
  - UPPER_CASE_WITH_UNDERSCORES for constants (`const int MAX_THREADS`).
  - `_` prefix for private member variables (`std::string _sessionToken;`).

- **Documentation**: Using Javadoc-style comments for functions to ensure clarity.

For more details, see the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html).

## Repository Structure

The project follows a standard C++ project layout to keep source code, headers, and tests organized.

```
.
├── .github
│   └── workflows
│       └── c-cpp.yml
├── include
│   ├── Board.h
│   ├── Piece.h
│   └── ...
├── src
│   ├── main.cpp
│   ├── Board.cpp
│   └── ...
├── tests
│   └── ...
├── .gitignore
├── CMakeLists.txt
└── README.md
```

## Contributing

Contributions should follow the standard GitHub workflow to maintain code quality and stability.

1. Create a new branch from `main` for your feature or bugfix.

2. Commit your changes to your branch.

3. Open a Pull Request (PR) to merge your changes back into `main`.

4. Ensure all automated checks and builds pass before merging.

The `main` branch must always remain clean and stable. Direct pushes to `main` are not permitted.