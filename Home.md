## The A-B-C of writing a Corfu example

1. Create a CorfuRuntime

You will need to supply runtime options to the constructor of class `CorfuRuntime`. The options are passed as a Map<Strong Object>. Do not create the map manually; use the Docopt to convert command-line arguments to an options map, as in (see http://docopt.org for more details):

    finalString doc = 
        "--h --help\n"
       +"--c <corfu-config>       The confguration string for Corfu [default:localhost:9000]\n";

    Map<String, Object> opts = new Docopt(doc).parse(args);

