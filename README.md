## Simple Interest Calculator

A simple Bash-based calculator that computes simple interest based on user-provided values.

### Features

- Accepts the principal amount from the user.
- Accepts the annual rate of interest (percentage).
- Accepts the investment or loan duration in years.
- Calculates simple interest using the standard formula.
- Displays the calculated interest and total amount.

### Formula

Simple interest is calculated using:

\[
SI = \frac{P \times R \times T}{100}
\]

Where:
- **P**: Principal amount
- **R**: Annual rate of interest (%)
- **T**: Time period (years)

Total amount:

\[
A = P + SI
\]

### Usage

1. Clone the repository:

   ```bash
   git clone https://github.com/MH2425/mcino-Introduction-to-Git-and-GitHub.git
   ```

2. Navigate to the project directory:

   ```bash
   cd mcino-Introduction-to-Git-and-GitHub
   ```

3. Make the script executable:

   ```bash
   chmod +x simple-interest.sh
   ```

4. Run the calculator:

   ```bash
   ./simple-interest.sh
   ```

### Example

```text
===== Simple Interest Calculator =====
Enter principal amount: 10000
Enter rate of interest (%): 5
Enter time period (years): 2

--------------------------------------
Principal:       10000
Rate:            5%
Time:            2 years
Simple Interest: 1000.00
Total Amount:    11000.00
--------------------------------------
```

### Requirements

- Bash shell
- `bc` utility for decimal calculations

**Note:** Make sure `bc` is installed on your system before running the script.
