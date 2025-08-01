# Troubleshooting & Known Issues

## IntelliJ: "This project contains no modules"

### 1. Check if the project has a .iml file

Look in your project directory for a file like yourProjectName.iml.

If it doesn't exist, IntelliJ might not have created a module yet.

### 2. Add a module manually

```File → Project Structure → Modules → + (Add) → New Module```

* Choose Java.
* Select the content root (your project folder).
* Finish the setup.

## IntelliJ not recognizing SDK?

- Open `File → Project Structure → Project`
- Set or add the correct JDK (e.g., Java 17)