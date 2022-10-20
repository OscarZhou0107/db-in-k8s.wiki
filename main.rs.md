- clap is used to parse and validate the string of command line arguments provided by the user at runtime.
`use clap::{App, Arg, ArgGroup, ArgMatches};`
- Match the args and get conf from conf file to call dbproxy/scheduler/sequencer `use o2versioner::util::conf::Conf;`
- `#[tokio::main]` is the main function for the asyn program
- `dbproxy_main(conf.dbproxy.get(index).unwrap().clone()).await ` dbproxy is up and waiting for connecting
- `scheduler_main(conf).await` scheduler is up
- `sequencer_main(conf.sequencer).await` sequencer is up
