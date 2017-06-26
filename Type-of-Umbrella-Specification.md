The most recent version of packtivity-with-umbrella-examples, we wanted to be able to include the entire Umbrella JSON spec inside the Packtivity YAML spec. 


### Running Packtivity with JSON Umbrella specification file

So now to run Packtivity with Umbrella you can either use an Umbrella JSON spec file as shown in the Packtivity spec below. Notice that we are using the `spec_url` parameter here. 
 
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

### Running Packtivity with reference to YAML Umbrella specification file
 
You can also use a reference to include the entire Umbrella specification inside the Packtivity spec.   
Note that this **_requires converting the Umbrella JSON file into a YAML file_** before editing the Packtivity spec file to include the reference. Also notice that we are using the `spec` parameter here.
 
#### Converting a JSON file to a YAML file

A python package, [file-type-converters](https://pypi.python.org/pypi/file-type-converters/0.0.4), has been published to make the JSON to YAML conversion easier.

You can install this package with `pip`.
    
    pip install file-type-converters

Once installed, from the command line, run the following to convert a JSON file into a YAML file.
    
    json2yaml.py <input_json_file> <output_yaml_file>

* The `input_json_file` is required
* The `output_yaml_file` is optional, to allow you to choose the name of your YAML file. If not specified, the YAML file will have the same name as the JSON input. The file will be created in the same location as the input file.

For more details on the file-type-converters package, see the [file-type-converters GitHub page](https://github.com/ecaldwe1/file-type-converters)
 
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
      spec: {$ref: ‘fast.umbrella.yaml’}

Note that Packtivity has been updated to convert the referenced YAML Umbrella specification back to JSON before running the Umbrella command. 