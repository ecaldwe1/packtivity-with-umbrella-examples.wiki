The most recent version of packtivity-with-umbrella-examples, we wanted to be able to include the entire Umbrella JSON spec inside the Packtivity YAML spec. 


### Running Packtivity with JSON Umbrella specification file

So now to run Packtivity with Umbrella you can use an Umbrella JSON spec file as shown in the Packtivity spec below. Notice that we are using the `spec_url` parameter here. The `spec_url` parameter can contain a URL to the file or the path to the specification file if it is stored on your system locally.
 
Packtivity specification file (.yml):  

    process:
      process_type: 'string-interpolated-cmd'
      cmd: 'echo Hello {parone} | tee {outputfile}'
    publisher:
      publisher_type: 'frompar-pub'
      outputmap:
        outputfile: outputfile
    environment:
      environment_type: 'umbrella'
      image: 'centos6' 
      spec_url: 'https://raw.githubusercontent.com/ecaldwe1/packtivity-with-umbrella-examples/master/fast.umbrella'

### Running Packtivity with reference to JSON Umbrella specification file
 
You can also use a reference to include the entire Umbrella specification inside the Packtivity spec.   
Note that this **_requires removing all tabs from the Umbrella specification_** before editing the Packtivity spec file to include the reference. Also notice that we are using the `spec` parameter here.
  
Packtivity specification file (.yml):

    process: 
      process_type: 'string-interpolated-cmd'
      cmd: 'echo Hello {parone} | tee {outputfile}'
    publisher:
      publisher_type: 'frompar-pub'
      outputmap:
        outputfile: outputfile
    environment:
      environment_type: 'umbrella'
      image: 'centos6' 
      spec: {$ref: ‘no-tabs-umbrella.json’}

If you do not remove the tabs from the Umbrella specification before trying to run a Packtivity with a `$ref` to the Umbrella specification, you will get the following error:

    ScannerError: while scanning for the next token
    found character '\t' that cannot start any token

and ultimately a JSONRefError.
