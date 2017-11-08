## What is a Micro Template?
You use micro templates to create the layers in a product stack. A product stack is a set of integrated products that work together as one product solution, such as an integration solution or a process and case management solution. A layer in a product stack includes the product instances and run-time components that logically function as a unit.

From the Stacks screen in the Command Central web user interface or using the CLI stacks commands, you can create a product stack with the infrastructure and run-time layers that you require. A layer in a product stack refers to a micro template and uses the properties defined in that template to create and configure the layer. You must define a micro template for each layer that you want to include in the product stack and create a layer type definition that references the micro template. A stack should have at least one infrasructure layer and as many run-time layers as required for the product solution. This means that you must:
- Define at least one infrastructure micro template and create a CCE-LAYER-TYPES-INFRA configuration instance that references that template. For example, you can define the following infrastructure micro templates:
 - Local infrastructure to install the local Platform Manager
 - Remote infrastructure to connect to a remote Platform Manager
 - Remote infrastructure to bootstraps Platform Manager on a remote machine
- Define a run-time micro template for each functional product unit and create a CCE-LAYER-TYPES-RUNTIME configuration instance that references that template. For example, you can have the following run-time micro templates:
 - license configuration
 - repository configuration
 - database configuration
 - credentials configuration
 - a run-time layer for a single product instance
 - a run-time layer for a product cluster

Important! Micro templates are used ONLY in the layer definitions to create and manage layers with the Command Central Stacks web user interface or the CLI stacks commands. Do not use micro templates with the CLI composite template commands.


## Using the Sample Micro Templates
You can start building stacks using the sample micro templates available at https://github.com/SoftwareAG/sagdevops-templates.git
To use the sample templates, you must first set up Command Central and import the micro templates as described in the readme file of the sagdevops-templates.git project.

## Creating a User-Defined Micro Template
Before you can use micro templates, you must install and configure Command Central as described in this help. You can also use the project at https://github.com/SoftwareAG/sagdevops-cc-server to automate setting up Command Central.
To create a micro template:
1/ Define the micro template YAML definition. See "Designing Micro Templates".
You can store the user-defined templates in a version control system to be able to test and re-use the templates.
2/ To create an instance of the CCE-LAYER-TYPES configuration type that references the user-defined micro template, use the sagcc create configuration data command, for example `sagcc create configuration data sag01 OSGI-CCE-ENGINE CCE-LAYER-TYPES --input  c:\inputs\layer_data.xml --password secret`.
The input file specifies layer details, such as the name of the layer type instance, the type of the layer, and the alias of the micro template to which the layer refers. You can also specify if the layer is scalable, that is if you can add more nodes after creating the layer.

TIP: To determine how to specify the data in the input file, use sagcc get configuration data to retrieve data for the same type of configuration instance you want to create. For example, run the following command: `sagcc get configuration data local OSGI-CCE-ENGINE RUNTIME-EXISTING --format xml` to get the configuration data for the `CCE-LAYER-TYPES-runtime-existing` configuration instance.
You can also use a micro template to define the layer configuration instances. See the sample layer definitions template at https://github.com/SoftwareAG/sagdevops-templates/tree/master/templates/sag-layer-defs

After creating the micro templates, you can use them to create layers and add them in a product stack using:
- the Stacks screen in the Command Central web user interface. See "Working with Software Stacks".
- the CLI stacks and layers commands, See "Stacks and Layers Commands".

<--!tsvety: When I define the template.yaml do I save it to a specific directory (that Command Central checks) or I can save it anywhere? If I save it anywhere how does Command Central know where it is? How do I import it in Command Central?-->
<--!tsvety: How about migration? How do we use stacks/layers/micro templates to migrate environments?-->
<--!tsvety: Also, I can't use the sagcc exec templates composite validate command to validate micro templates? Is that correct?The way to test a micro template operationally (if the template works) is to create a layer in a stack and check the status in Jobs view during the provisioning operaiton, right?-->



## Designing Micro Templates
Micro templates are defined as a single template.yaml file, based on the Command Central DSL template definition. Each micro template is stored in a separate folder that contains a template definition file, named template.yaml.
To design a micro template, you fist determine whether the template will be used to create an infrastructure layer or a run-time layer. Templates that you use to install and configure Platform Manager are infrastructure micro templates. Templates that you use to install and configure products (and their hosted run-time components) are run-time micro templates. Both types of micro templates include the following template definition sections:
- environments
- layers
- templates
- provisioning

In addition to the listed sections, the infrastructure micro templates include a `nodes` section. Run-time micro templates do not have a `nodes` section.
For details about each section and its parameters, see the Template Reference Definition topics in the Command Central online help.

## When to use a composite template and when micro templates?
<--!tsvety: I feel like we should say something about when to go for a composite template and when for micro templates; any thoughts in addition or in place of what I have below?-->

If you use a single composite template to provision a very large environment, the composite template could get very long and complex. In such cases, you can split the composite template into layers, define a micro template for each layer and create a product stack out of the layers.
A composite template works best when you want to use a single template from which you create different environments, using external environment properties files for each environment type (development, test, and production).

## Tips for Writing in YAML
<--!tsvety: I want to add a small section with tips how to avoid making syntax errors in YAML. Could we add something else to the list?-->

The following tips could help you minimize syntax errors when writing in YAML:
- Use a text editor that supports colour coding and validates YAML.
- Set the text editor encoding to UTF-8.
- Do not use tabs. Use only space characters in the YAML syntax.
- YAML is case sensitive.
- YAML considers that a line indented with more spaces than the section or parameter on the previous line is nested inside that section or parameter in a parent/child relationship. If you want to nest several lines in the same parent section, you should indent all "children" lines with the same number of spaces.

## Infrastructure Micro Template Reference

You can find sample infrastructure micro templates at https://github.com/SoftwareAG/sagdevops-templates
```
alias: sag-spm               #REQUIRED A unique alias for the template.
                             #Validated, do not use ^\w+[\w\-\.]*$
description:                 #Optional description of the template 

environments:
  default:  
    nodes: ${}               #REQUIRED For local bootstrap: The unique alias of a new node. Example: dev${spm.port}
                             #For remote bootstrap: a list of the hostnames of the remote hosts. Example: host1,host2
    install.dir: ${}         #REQUIRED For local bootstrap: A unique installation directory.Example: /home/user/dev${spm.port}
                             #For remote bootstrap: the installation directory on the remote hosts. Example: /home/user/softwareag
    cc.installer: ${}        #REQUIRED The Command Central bootstrap installer to use for bootstrapping Platform Manager.
    spm.port: 8092           #The HTTP port of Platform Manager. Default: 8092
    os.credentials.key: ${}  #For remote bootstrap: The SSH credentials to use to connect to the remote hosts.
    spm.credentials.key:     #The credentials alias for the Platform Manager "Administrator" user. Default: DEFAULT_ADMINISTRATOR

layers:
  infra:                     #REQUIRED The definition of the infrastructure layer
    templates:
      - spm                  #The alias of the Plaform Manager inline template defined in "templates".

templates:
  spm:                       #An alias for the Platform Manager inline template. Validated, do not use ^\w+[\w\-\.]*$
    products:
      SPM:                   #The product ID of Platform Manager
        OSGI-SPM:            #REQUIRED Registers OSGI-SPM as an infrastructure layer instance.

provision:
  default:
    infra: ${nodes}          #A node (for local bootstrap) or a list of nodes (for remote bootstrap) on which to provision the infrastructure layer.

nodes:                       #Details about how to install Platform Manager.
  default:
    ${node}:
      host: localhost        #For local bootstrap: The same host as the host on which Command Central runs.
      port: ${spm.port}      #The number of the Platform Manager port.
      secure: false                   # Whether to use HTTPS (true) or HTTP (false). Always start with HTTP.
      credentials: ${spm.credentials.key}  #The credentials alias for the Platform Manager "Administrator" user.
      bootstrapInfo:
        installer: ${cc.installer}    #The Command Central bootstrap installer to use for bootstrapping Platform Manager.
        installDir: ${install.dir}    #The installation directory of Platform Manager.
        credentials: ${os.credentials.key} #For remote bootstrap: the SSH credentials to connect to the remote hosts.
        version: "${release}"        # The release version of the Platform Manager node. For backward compatibity when "cc.installer" is not available.
```
##Run-time Micro Template Reference
You can find sample run-time micro templates at https://github.com/SoftwareAG/sagdevops-templates
```
alias: sag-<product>                                       #REQUIRED A unique alias for the template. Validated, do not use ^\w+[\w\-\.]*$
description:                                               #OPTIONAL Description, not validated.

environments:                                              #Input parameters for the template.
  default:                                                 #Default parameters for the product instance.
    product.instance.name: default                         #Name of the product instance
    product.license.key.alias: ${}                         #REQUIRED The alias of the product license key file.
    product.http.port:                                     #The number of the HTTP port 
    product.https.port:                                    #The number of the HTTPS port
    product.jmx.port:                                      #The number of the JMX port
    product.memory.max:                                    #Maximum memory size
    product.fixes:                                         #A list of fixes to apply for the product
     - ...

layers:
  runtime:                                                 #REQUIRED The definition of the run-time layer.
    productRepo: ${repo.product}                           #Specifies a repository from which to install the products.
    fixRepo: ${repo.fix}                                   #Specifies a repository from which to install the fixes for the products.
    assetRepo: ${repo.asset}                               #Specifies a repository from which to install assets for the products.
    templates:
      - product                                            #The alias of the inline product template defined in the "templates" section.
                                                           #Command Central creates the product instance first and then provisions the hosted component on the existing product instance.
      - hosted-component                                   #A template for a component hosted by the product. For example, Application Platform on Integration Server.

templates:                                                 #REQUIRED Defines the inline templates for the product and its hosted components.
  product:                                                 #REQUIRED An alias for the inline template. Validated, do not use ^\w+[\w\-\.]*$
    licenses:                                              #The license alias for the product license key.
      "target/licenseKey": "${alias}"
    fixes: ${product.fixes}                                #List of fixes to apply for the product.
    products:                                              #The product to install from "productRepo: ${repo.product}"
      productID:                                           #REQUIRED The ID of the product.
                                                           #To retrieve a list of product IDs, run this command: cc list repository products content <repositoryName>
        ${product.instance.name}:                          #REQUIRED The name of the product instance. You must define only one product instance.
          http.port: ${product.http.port}                  #Specify parameters for the product instance.
          https.port: ${product.https.port}
          jmx.port: ${product.jmx.port}
          configuration:                                   #Specify the configuration settings for productID/${product.instance.name}
            runtimeComponentID:                            #The ID of a run-time component.
              CONFIG-TYPE1:                                #A configuration type supported by "runtimeComponentID".
                COMMON-TYPE1-instance1:                    #A new or existing configuration instance of CONFIG-TYPE1.
                  <field>:
                  <field>:
   hosted-component:                                       #REQUIRED An alias for the inline template of the hosted component.
                                                           #Validated, do not use ^\w+[\w\-\.]*$
     fixes: ${hosted.component.fixes}                      #Fixes to apply for the hosted component.
     products:
       hostedComponentID:                                  #REQUIRED The ID of the hosted component.
       productID:                                          #The ID of the product that hosts the component.
         ${product.instance.name}:                         #The name of the product instance created by the "product" inline template
           package.list:                                   #The name of the package of the hosted component to provision on the existing product instance.

provision:
  default:
    runtime: ${nodes}                                      #A list of nodes on which to install the "runtime" layer.
```

