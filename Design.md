# Use Cases
## In Application
When image-registration is used in an application:
```mermaid
flowchart TD;
Input[Input two images and parameters] --> Register[Register two images];
Register --> Output[Output the transformation];
```

## Interactive Testing
When performing interactive testing in this project to debug the registration engine:
```mermaid
flowchart TD;
Change[Tester changes parameters];
Input[Input two images and parameters];
Register[Register two images];
Calculate[Calculate intermediate result and overlap image];
Output[Output the transformation, intermediate result and overlap image];

Change --> Input --> Register --> Calculate --> Output --> Change;
```

# Workflow

# Volatility

# Components

# Sequence

# API

