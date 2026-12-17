# Data Types
# Goal
To showcase the different data types that systemverilog offers

# Data types
```mermaid
graph TD
    DataTypes[Data types]
    DataTypes --> Integer[Integers]
        Integer --> Signed[Signed]
            Signed --> 2State[2-State]
                --> shortint
                --> int
                --> longint
                --> byte
            Signed --> 4State[4-State]
                --> integer
        Integer --> UnSigned[Unsigned]
            UnSigned --> 2StateUnsigned[2-State]
                --> bit[bit]
                
            UnSigned --> 4StateUnsigned[4-State]
                    --> logic
                    --> reg
                    --> time

        
        
        

    
    DataTypes --> Real[Real]

    
```


# Integer Data types
## How are they clasified?
They are classified into Signed Vs Unsigned  and
2 State Vs 4 State. Thererore, a data type can be Signed 2-State or 4-State  and Unsigned 2-State or 4-State.

```mermaid
graph TD
    Integer[Integer Data types]
    Integer --> Signed[Signed]
    
    Integer --> Unsigned[Unsigned]
    Integer --> 2State[2-State]
    Integer --> 4State[4-State]
    2State --> Zero[0]
    2State --> One[1]
    4State --> Zero
    4State --> One
    4State --> Z[Z]
    4State --> X[X]
```

on Integers we have
- bit    (2 State, Unsigned)

- byte   (2 State, Signed)  (8 bits)
- int    (2 State, Signed)  (32 bits)
- shortint (2 State, Signed)  (16 bits)
- longint  (2 State, Signed)  (64 bits)

- logic  (4 State, Unsigned)
- time   (4 State, Unsigned)  (64 bits)
- reg   (4 State, Unsigned)  
- integer (4 State, Signed)  (32 bits)

Unsigned types can become signed by adding the word signed

```
    logic [7:0] myunsignedvar;
    logic signed [7:0] mysignedvar;

```


When a data type is signed the Most Significan Bit (MSB) is determins if the it is possitive (0) or negative (1)

The Z value means high impedance. (Probably, connected to many outputs, and the values has not been defined yet)

The X value means Unknown.(Not connected, or not initialized, Without a driver)

## Bits vs Bytes
Watch out! On systemverilog a bit is unsigned while a byte is signed.
```
    bit [7:0] is Not the same as byte
    bit signed [7:0]  is equals to byte
```



# Real Data types













# How to define a variable?
```
<data type> myvariablename;
<data type> myvariablename = mydefaultvalue;

```

# What are they for?
Variables are to store values.
May not be to connect gates or to represent wires.

# How to convert a data type into another?

