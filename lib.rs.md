
- `  pub mod comm;`

-   ` pub mod core;`
-   ` mod dbproxy;`
-   ` mod scheduler;`
-   ` mod sequencer;`
-   ` pub mod util;`
 
-   ` pub use dbproxy::main as dbproxy_main;`
-   ` pub use scheduler::main as scheduler_main;`
-   ` pub use sequencer::main as sequencer_main;`
```
o2versioner
├── src  
│  ├── comm       # communication-related
│  ├── core       # core data structure and algorithm
│  ├── dbproxy    # dbproxy library
│  ├── scheduler  # scheduler library
│  ├── sequencer  # sequencer library
│  ├── util       # utility library
│  ├── lib.rs     # declaration of the mods above
│  └── main.rs    # main executable
└── tests         # system level testing

```