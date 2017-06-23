The most recent version of packtivity-with-umbrella-examples, we wanted to be able to include the entire Umbrella JSON spec inside the Packtivity YAML spec. 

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

OR 
 
you can use a reference to include the entire Umbrella specification inside the Packtivity spec.   
Note that this **_requires converting the Umbrella JSON file into a YAML file_** before editing the Packtivity spec file to include the reference. Also notice that we are using the `spec` parameter here.
 
*** Instructions Coming Soon for Converting your JSON to YAML!! ***
 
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