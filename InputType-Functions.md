## inputType

pyUDLF input class. Responsible for handling the parameters and their values.

----------------------
* [init_parameters](#init_parameters) 
* [init_data](#init_data)
* [set_method_name](#set_method_name)
* [set_output_file_format](#set_output_file_format)  
* [set_output_matrix_type](#set_output_matrix_type) 
* [set_output_rk_format](#set_output_rk_format)   
* [set_output_file_path](#set_output_file_path)  
* [set_input_matrix_type](#set_input_matrix_type) 
* [set_matrix_to_rk_sorting](#set_matrix_to_rk_sorting)
* [set_input_images_path](#set_input_images_path) 
* [set_input_rk_format](#set_input_rk_format)
* [set_input_files](#set_input_files) 
* [set_ranked_lists_size](#set_ranked_lists_size)
* [set_dataset_size](#set_dataset_size) 
* [set_lists_file](#set_lists_file)
* [set_classes_file](#set_classes_file) 
* [set_output_log_file](#set_output_log_file) 
* [set_param](#set_param)  
* [get_param](#get_param)   
* [get_method_name](#get_method_name) 
* [get_classes_file](#get_classes_file) 
* [get_lists_file](#get_lists_file) 
* [get_dataset_size](#get_dataset_size) 
* [get_output_log_file](#get_output_log_file) 
* [get_output_file_format](#get_output_file_format) 
* [get_output_matrix_type](#get_output_matrix_type) 
* [get_output_rk_format](#get_output_rk_format) 
* [get_output_file_path](#get_output_file_path) 
* [get_input_matrix_type](#get_input_matrix_type) 
* [get_input_rk_format](#get_input_rk_format) 
* [get_matrix_to_rk_sorting](#get_matrix_to_rk_sorting) 
* [get_input_images_path](#get_input_images_path) 
* [get_input_files](#get_input_files)
* [add_new_parameter](#add_new_parameter)
* [add_input_files](#add_input_files)
* [write_config](#write_config)
* [list_parameters_names](#list_parameters_names)
* [list_param_full](#list_param_full)
* [list_param](#list_param)
* [list_param_info](#list_param_info)
* [list_method_info](#list_method_info)


----------------------
## init_parameters
pyUDLF, through the path provided by the config_path variable ( run_calls ), will read the parameters and values from the configuration file, defaulting to the object created from the inputType class.

**INTERNAL USE ONLY**

----------------------
## init_data
**pensar como escrever!!!!!!!!!!!!!**

----------------------
## set_method_name

**Description:**

Sets a new value for the "method name" parameter.

**Prototype:**

* set_method_name(value: **string**):

**Parameters:**

value: new value for the method name.

**Return value:**

valor de retorno

**Example:**

EXEMPLO

----------------------
## set_output_file_format
Sets a new value for the "output file format" parameter.

* set_output_file_format(value: **string**):

value: new value for the output file format.

----------------------
## set_output_matrix_type
Sets a new value for the "output matrix type" parameter.

* set_output_matrix_type(value: **string**):

value: new value for the output matrix type.

----------------------
## set_output_rk_format
Sets a new value for the "output rk format" parameter.

* set_output_rk_format(value: **string**):

value: new value for the PARAMETER.

----------------------
## set_output_file_path
Sets a new value for the "output file path" parameter.

* set_output_file_path(value: **string**):

value: new value for the PARAMETER.

----------------------
## set_input_matrix_type
Sets a new value for the "input matrix tyoe" parameter.

* set_input_matrix_type(value: **string**):

value: new value for the PARAMETER.

----------------------
## set_matrix_to_rk_sorting
Sets a new value for the "matrix to rk sorting" parameter.

* set_matrix_to_rk_sorting(value: **string**):

value: new value for the PARAMETER.

----------------------
## set_input_images_path
Sets a new value for the "input images path" parameter.

* set_input_images_path(value: **string**):

value: new value for the PARAMETER.

----------------------
## set_input_rk_format
Sets a new value for the "input rk format" parameter.

* set_rk_format(value: **string**):

value: new value for the PARAMETER.

----------------------
## set_input_files
**PENSAR COMO ESCREVER< TEM VARIAS FORMAS DE SETAR O PARAMETRO)
Sets a new value for the "input files" parameter.

* set_input_files(value: **string**):

value: new value for the PARAMETER.

----------------------
## set_ranked_lists_size
Sets a new value for the all ranked lists sizes parameters.

* set_ranked_lists_size(value: **string**):

value: new value for **all** ranked list sizes.

----------------------
## set_dataset_size
Sets a new value for the "dataset size" parameter.

* set_dataset_size(value: **string**):

value: new value for the PARAMETER.

----------------------
## set_lists_file
Sets a new value for the "list file" parameter.
This parameter must contain the path to the list file.

* set_lists_file(value: **string**):

value: new value for the lists file.

----------------------
## set_classes_file
Sets a new value for the "classes file" parameter.
This parameter must contain the path to the classes file.

* set_classes_file(value: **string**):

value: new value for the PARAMETER.

----------------------
## set_output_log_file
Sets a new value for the "output log file" parameter.

* set_output_log_file(value: **string**):

value: new value for the output log.

----------------------
## set_param
Sets a new value for the desired parameter.

* set_param(param: **string**, value: **string**):

param: Parameter that will receive the new value.

value: New value for the parameter.

----------------------
## get_param
Returns the value of the desired parameter.

* get_param(param: **string**):

param: Parameter that will have its value returned.

----------------------
## get_method_name
Returns a variable of type **string** with the value of the "method name" parameter.

* get_method_name()

----------------------
## get_classes_file
Returns a variable of type **string** with the value of the "classes file" parameter.

* get_classes_file()

----------------------
## get_lists_file
Returns a variable of type **string** with the value of the "lists file" parameter.

* get_lists_file()

----------------------
## get_dataset_size
Returns a variable of type **string** with the value of the "dataset size" parameter.

* get_dataset_size()

----------------------
## get_output_log_file
Returns a variable of type **string** with the value of the "output log file" parameter.

* get_output_log_file()

----------------------
## get_output_file_format
Returns a variable of type **string** with the value of the "otput file format" parameter.

* get_output_file_format()

----------------------
## get_output_matrix_type
Returns a variable of type **string** with the value of the "output matrix type" parameter.

* get_output_matrix_type()

----------------------
## get_output_rk_format
Returns a variable of type **string** with the value of the "rk format" parameter.

* get_output_rk_format()

----------------------
## get_output_file_path
Returns a variable of type **string** with the value of the "output file path" parameter.

* get_output_file_path()

----------------------
## get_input_matrix_type
Returns a variable of type **string** with the value of the "input matrix type" parameter.

* get_input_matrix_type()

----------------------
## get_input_rk_format
Returns a variable of type **string** with the value of the "input rk format" parameter.

* get_input_rk_format()

----------------------
## get_matrix_to_rk_sorting
Returns a variable of type **string** with the value of the "matrix to rk sorting" parameter.

* get_matrix_to_rk_sorting()


----------------------
## get_input_images_path
Returns a variable of type **string** with the value of the "input images path" parameter.

* get_input_images_path()

----------------------
## get_input_files
**PENSAR COMO ESCREVER**

----------------------
## add_new_parameter
Adds a new parameter to the configuration file. Normally used by pyUDLF itself to add parameters for FUSION execution, and the ranked lists used are in a variable and not saved on the computer. But you can use it if you want to add a new parameter.

* add_new_parameter(param: **string**, value: **string**)

param: New parameter name.

value: Nem parameter value.

----------------------
## add_input_files
Used when you want to add ranked lists for FUSION runs, or when you want to transform a UDL run to FUSION by adding new ranked lists.

* add_input_files(value: *CONFERIR*):

value -> 

----------------------
## write_config
This function writes a new config to the specified path. The path must contain the name of the new config.

* write_config(path= **string**)

path -> Path of the new config with the name. Ex: "user/desktop/new_config.ini"

----------------------
## list_parameters_names
Displays only the names of all the config parameters.

* list_parameters_names()

----------------------
## list_param_full
Displays all parameters with their values and information.

* list_param_full()

----------------------
## list_param
Displays all parameters with their values but without the information.

* list_param()

----------------------
## list_param_info
Displays the **desired parameter** with its value and information

* list_param_info(param: **string**)

param -> Desired parameter for displaying your data.

----------------------
## list_method_info
In udlf methods are used to recalculate how equal the images are. These methods, e.g. CPRR, RLSIM,..., have unique values for each of them. This function displays all data for a single desired method.

* list_method_info(method: **string**):

method: Desired method to have your data displayed on the screen. Such as "CPRR", "RLSIM",...

----------------------