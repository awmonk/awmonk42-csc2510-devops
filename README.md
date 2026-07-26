# CSC 2510: Introduction to DevOps and Unix

Coursework and lab exercises from CSC 2510 at Tennessee Technological University. The repository explores Unix command-line tooling, shell scripting, systems administration, and a small Apache web-server deployment.

## Repository contents

- `ubuntuASCII.sh` prints a colorized Ubuntu logo in the terminal.
- `csvAdd.sh` reads a two-column CSV file and writes the original columns plus their sum.
- `lab-12/` contains sample text files used by a Unix lab.
- `awmonk42-csc2510-infrastructure/config/apache2.conf` contains the Apache configuration used for the infrastructure exercise.
- `awmonk42-csc2510-infrastructure/site/` contains the static page served by Apache.

## Requirements

- A Unix-like shell with Bash
- `bc` for decimal arithmetic in `csvAdd.sh`
- Apache HTTP Server for the infrastructure exercise

## Running the shell exercises

Make a script executable and run it from the repository root:

```bash
chmod +x ubuntuASCII.sh csvAdd.sh
./ubuntuASCII.sh
./csvAdd.sh path/to/input.csv
```

The CSV script expects a header followed by rows containing two comma-separated numeric values. It writes the transformed CSV to standard output, so it can be redirected to a file:

```bash
./csvAdd.sh input.csv > output.csv
```

## Apache demo

The `awmonk42-csc2510-infrastructure` directory contains the configuration and static assets for an Apache VM demonstration. Apache configuration paths and enabled modules vary by operating system, so review the supplied configuration before applying it to a machine.

## Author

Austin Monk — Computer Science, Tennessee Technological University
