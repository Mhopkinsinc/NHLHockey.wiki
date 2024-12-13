```
hockey.asm (Main Game File)
│
├── Core System Files
│   ├── Main.asm (EA Startup & Logo)
│   ├── TeamData.asm (Team Data)
│   │   ├── Team Statistics
│   │   ├── Player Rosters
│   │   ├── Team Colors
│   │   └── Team Properties
│   ├── Frames.asm (Graphics Data Tables)
│   ├── RAM.asm (RAM Allocation & Equates)
│   └── Video.asm (Video/Graphics System)
│
├── Game Logic Files
│   ├── Logic.asm (Player Logic)
│   ├── Middle.asm (Support Functions)
│   └── Penalty.asm (Penalty System)
│
├── System Files (included via Main.asm)
│   ├── macros/genesis.mac (Genesis Macros)
│   ├── sega/SegaInit.asm (Sega Initialization)
│   ├── sega/SegaIDTable.asm (Sega ID Data)
│   └── EA Logo.bin
│
└── Resource Files
   ├── Sound/Hockey.snd
   │
   ├── Animation Files
   │   ├── Puck.anim
   │   ├── Sprites.anim
   │   └── Crowd.anim
   │
   ├── Palette Files (Graphics/Pals)
   │   ├── Team Palettes
   │   │   ├── Bruinsh.pal / Bruinsv.pal (Boston)
   │   │   ├── sabresh.pal / sabresv.pal (Buffalo)
   │   │   ├── flamesh.pal / flamesv.pal (Calgary)
   │   │   ├── blackhawksh.pal / blackhawksv.pal (Chicago)
   │   │   ├── Redwingsh.pal / Redwingsv.pal (Detroit)
   │   │   ├── oilersh.pal / oilersv.pal (Edmonton)
   │   │   ├── whalersh.pal / whalersv.pal (Hartford)
   │   │   ├── Kingsh.pal / Kingsv.pal (Los Angeles)
   │   │   ├── northstarsh.pal / northstarsv.pal (Minnesota)
   │   │   ├── canadiensh.pal / canadiensv.pal (Montreal)
   │   │   ├── devilsh.pal / devilsv.pal (New Jersey)
   │   │   ├── islandersh.pal / islandersv.pal (NY Islanders)
   │   │   ├── rangersh.pal / rangersv.pal (NY Rangers)
   │   │   ├── flyersh.pal / flyersv.pal (Philadelphia)
   │   │   ├── penguinsh.pal / penguinsv.pal (Pittsburgh)
   │   │   ├── nordiquesh.pal / nordiquesv.pal (Quebec)
   │   │   ├── Sharksh.pal / Sharksv.pal (San Jose)
   │   │   ├── bluesh.pal / bluesv.pal (St. Louis)
   │   │   ├── mapleleafsh.pal / mapleleafsv.pal (Toronto)
   │   │   ├── canucksh.pal / canucksv.pal (Vancouver)
   │   │   ├── capitalsh.pal / capitalsv.pal (Washington)
   │   │   └── jetsh.pal / jetsv.pal (Winnipeg)
   │   │
   │   └── Conference Palettes
   │       ├── Campbellh.pal / Campbellv.pal
   │       └── Walesh.pal / Walesv.pal
   │
   └── Map Files
       ├── TeamBlocks.map.jim
       ├── new_Title1.map.jim
       ├── Title2.map.jim
       ├── NHLSpin.map.jim
       ├── Scout.map.jim
       ├── Framer.map.jim
       ├── FaceOff.map.jim
       ├── IceRink.map.jim
       ├── Refs.map.jim
       ├── BigFont.map.jim
       ├── SmallFont.map.jim
       ├── Arrows.map.jim
       ├── Stanley.map.jim
       └── EASN.map.jim
```