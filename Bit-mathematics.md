Example:
`````
#include <MemMath.h>

int main() {
    setLow(DDRB, 0);
    setHign(PORTB, 0);
    while (1) {
        if (bitIsLow(PINB, 0)) {
             waitLow(PINB, 0);
        }
    }
}
`````

List of all functions:
- setLow(A, N)
Function sets bit N (zero-based) in variable A to zero.
Example:
````````
A = 0x05;
setLow(A, 2); // A == 0x01;
````````
- setHigh(A, N)
Function sets bit N (zero-based) in variable A to one.
Example:
````````
A = 0x01;
setHigh(A, 2); // A == 0x05;
````````

