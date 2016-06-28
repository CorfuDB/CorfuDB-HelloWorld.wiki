## The A-B-C of writing a Corfu example

1. Create a CorfuRuntime

You will need to supply runtime options to the constructor of class `CorfuRuntime`. The options are passed as a Map<Strong Object>. Do not create the map manually; use the Docopt to convert command-line arguments to an options map, as in (see http://docopt.org for more details):

    finalString doc = 
        "--h --help\n"
       +"--c <corfu-config>       The confguration string for Corfu [default:localhost:9000]\n";

    Map<String, Object> opts = new Docopt(doc).parse(args);
    CorfuRuntime runtime = new CorfuRuntime((String)opts.get("-c"))
                        .connect();

2. Next, open a stream. The stream has a unique name (a String), and an associated class-type of the object it backs. The first time the stream is opened by any application, the stream is created, and an object is instantiated with no initial value. For example, to associate an Integer with a Corfu stream named "SimpleCounterExample", do as follows:

      Integer SharedCounter = runtime.getObjectsView().build()
                .setType(Integer.class)
                .setStreamName("SimpleCounterExample")
                .open();
  
After this call, there is a shared counter that applications may manipulate.