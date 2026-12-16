```mermaid
graph TD
    A[Study Note] --> B{Has Code?}
    B -->|Yes| C[Link to /code]
    B -->|No| D[Keep in /notes]
```


```mermaid
sequenceDiagram
    autonumber
    participant Initiator
    participant Bus
    participant Target

    Initiator->>Bus: Request (Addr, WriteData)
    activate Bus
    Bus->>Target: Forward Transaction
    activate Target
    Target-->>Bus: Acknowledge (Ready)
    deactivate Target
    Bus-->>Initiator: Response (OKAY)
    deactivate Bus

    Note over Initiator,Target: Transaction complete in 2 cycles
```


```mermaid
stateDiagram-v2
    [*] --> IDLE

    IDLE --> FETCH : start == 1
    FETCH --> DECODE : mem_ready == 1
    DECODE --> EXECUTE : valid_op
    DECODE --> ERROR : invalid_op

    state EXECUTE {
        [*] --> ALU_OP
        ALU_OP --> WRITEBACK : done
        WRITEBACK --> [*]
    }

    EXECUTE --> IDLE : complete
    ERROR --> IDLE : reset
```

```mermaid
block-beta
    columns 3

    block:FrontEnd:1
        columns 1
        Fetch["Fetch Unit"]
        Decode["Decode Unit"]
    end

    space

    block:Execution:1
        columns 1
        ALU["ALU"]
        LSU["Load/Store Unit"]
    end

    Fetch --> Decode
    Decode --> ALU
    Decode --> LSU
```


```mermaid
packet-beta
    0-7: "Opcode (8 bits)"
    8-11: "Mode (4 bits)"
    12-15: "Reserved"
    16-31: "Payload Length (16 bits)"
    32-63: "Base Address (32 bits)"
```



```mermaid
flowchart TB
    subgraph SoC["System on Chip (Outer Block)"]
        direction LR
        subgraph CPU["CPU Core"]
            Fetch["Fetch"] --> Decode["Decode"] --> Exec["Execute"]
        end
        
        SRAM["Shared SRAM"]
        Exec <--> SRAM
    end

    DRAM["External DRAM"]
    SRAM <--> DRAM
```