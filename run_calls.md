## run_calls

Class focused on the UDLF execution calls. As a rule, for UDLF to work properly it is necessary to have a binary and a [configuration](#https://github.com/UDLF/UDLF/wiki/Configuration) file. But pyUDLF allows other ways of execution, such as an input class or with a configuration file. It also makes sure that all the necessary files exist. All through this class.

----------------------
## Functions

* [bin_path](#bin_path)
* [config_path](#config_path)
* [setBinaryPath](#setBinaryPath)
* [setConfigPath](#setConfigPath)
* [getBinaryPath](#getBinaryPath)
* [getConfigPath](#getConfigPath)
* [download_url](#download_url)
* [verify_bin](#verify_bin)
* [run_platform](#run_platform)
* [verify_running](#verify_running)
* [runWithConfig](#runWithConfig)
* [run](#run)

----------------------
## bin_path
String variable that holds the path of the binary. Used internally throughout pyUDLF. Defaults to the user path.

 **Internal use.**

----------------------
## config_path
String variable that holds the path of the config. Used internally throughout pyUDLF. Defaults to the user path.

 **Internal use.**

----------------------
## setBinaryPath

**Description:**

Sets a new value for the bin_path variable. Accepts only string values.

**Prototype:**

* setBinaryPath(path: **string**)

**Parameters:**

path -> new value for the binary path.

**Return value:**

There is no return.

**Example:**

EXEMPLO

----------------------
## setConfigPath

**Description:**

Sets a new value for the config_path variable. Accepts only string values.

**Prototype:**

* setConfigPath(path: **string**)

**Parameters:**

path -> new value for the configuration file path.

**Return value:**

There is no return.

**Example:**

EXEMPLO

----------------------
## getBinaryPath

**Description:**

Returns a string variable with the value of bin_path, which is the path to the binary.

**Prototype:**

* getBinaryPath()

**Parameters:**

This function has no parameter.

**Return value:**

String value with the bin_path.

**Example:**

EXEMPLO

----------------------
## getConfigPath

**Description:**

Returns a string variable with the value of config_path, which is the path to the configuration file.

**Prototype:**

* getConfigPath()

**Parameters:**

This function has no parameter.

**Return value:**

String value with the config_path.

**Example:**

EXEMPLO

----------------------
## download_url
**Internal use only**

Function responsible for downloading the binary or config. When necessary.

----------------------
## verify_bin
**Internal use only**

Checks the existence of the binary and the config. It also controls the download of files.

----------------------
## run_platform
**Internal use only**

Check the operating system that pyUDLF is running, windows or linux. Different execution commands.

----------------------
## verify_running
**Internal use only**

Check execution. Displaying runtime errors.

----------------------
## runWithConfig

**Description:**

Run udlf with an existing config. A configuration file is required.

**Prototype:**

* runWithConfig(config_file: **string**, get_output: **boolean**)

**Parameters:**

config_file: config path to be used when running udlf.

get_output: If **true** it executes and returns the values of the execution, if **false** it just executes.

**Return value:**

Returns an object of an output class.

**Example:**

EXEMPLO

----------------------
## run

**Description:**

executes udlf with an object from the inputType class, created by the user.

**Prototype:**

* run(input_type: **string**, get_output: **bool**)

**Parameters:**

input_type: object of an inputType class.

get_output: If **true** it executes and returns the values of the execution, if **false** it just executes.

**Return value:**

Returns an object of an output class.

**Example:**

EXEMPLO

----------------------