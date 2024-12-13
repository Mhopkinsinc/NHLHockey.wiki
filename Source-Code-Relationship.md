```mermaid
flowchart TB
    Hockey["hockey.asm\n(Main Game File)"]

    subgraph CoreFiles["Core System Files"]
        direction TB
        Main["Main.asm\n(EA Startup & Logo)"]
        TeamData["TeamData.asm\n(Team Data)"] 
        Frames["Frames.asm\n(Graphics Data Tables)"]
        RAM["Ram.asm\n(RAM Allocation & Equates)"]
        Video["Video.asm\n(Video/Graphics System)"]
    end

    subgraph LogicFiles["Game Logic Files"]
        direction TB
        Logic["Logic.asm\n(Player Logic)"]
        Middle["middle.asm\n(Support Functions)"]
        Penalty["Penalty.asm\n(Penalty System)"]
    end

    subgraph SystemFiles["System Files"]
        direction TB
        Macros["macros/genesis.mac\n(Genesis Macros)"]
        SegaInit["sega/SegaInit.asm\n(Sega Initialization)"]
        SegaID["sega/SegaIDTable.asm\n(Sega ID Data)"]
        EALogo[".bin EA Logo"]
    end

    subgraph ResourceFiles["Resource Files"]
        direction TB
        Sound["Sound/Hockey.snd"]
        
        subgraph AnimFiles["Animation Files"]
            direction TB
            Puck --> Sprites --> Crowd
        end

        subgraph MapFiles["Map Files"]
            direction TB
            TeamBlocks --> NewTitle
            NewTitle --> Title2
            Title2 --> NHLSpin
            NHLSpin --> Scout
            Scout --> Framer
            Framer --> FaceOff
            FaceOff --> IceRink
            IceRink --> Refs
            Refs --> BigFont
            BigFont --> SmallFont
            SmallFont --> Arrows
            Arrows --> Stanley
            Stanley --> EASN
        end
    end

    Hockey --> CoreFiles
    Hockey --> LogicFiles
    Hockey --> ResourceFiles
    Main --> SystemFiles
```
