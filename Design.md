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

# Volatility
* **Image Format**: Bit depth, number of channels, pixel padding...
* **Algorithm**
* **Transformation**: Rigid or deform-able

# Components
* **ImageReader**: Encapsulates image formats. All the algorithm needs is to be able to read images. The library will define `ImageReader` interface for the caller to implement.
* **RegistrationEngine**: Encapsulates the algorithms.
* **Transformation**: Encapsulates the transformation types.

```mermaid
classDiagram
RegistrationEngine "1" --> "2" ImageReader : uses
RegistrationEngine "1" --> "1" Transformation: uses

class RegistrationEngine {
  Initialize()
  Register()
}
class ImageReader {
  <<interface>>
  width
  height
  getIntensity(x, y)
}
class Transformation {
  <<interface>>
  transform(x, y)
}
```
# Sequence

# API

