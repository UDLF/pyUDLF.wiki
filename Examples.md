## How To (first/basic steps)
PyUDLF enables new ways to manage UDLF. But the right sequence of operations would be:
1) [Setting the file paths](#Setting the file paths).
2) Setting the values for the parameters(#Setting the values for the parameters).
3) Execution(#Execution).
4) Results, if requested at execution(#Results).

But first you need to know how to execute them, just follow the step-by-step instructions below:

**1) Setting the file paths:**

udlf requires the binary file and the configuration file to run. So in pyUDLF we have the variables "bin_path" and "config_path", available in the [run_calls]() page, they store the complete paths to these mandatory files, however, if the user decides not to define these paths, they have as default value the system user path and on execution pyUDLF will check for them and if it doesn't find them, it will download them in this default path. If the path to the [configuration](https://github.com/UDLF/UDLF/wiki/Configuration) file is set, the values that will be in the parameters of the [inputType](https://github.com/UDLF/pyUDLF/wiki/InputType-Functions) class will be those of this configuration file. So there are two ways to set these paths:

first: do nothing
```python
#User path
from pyUDLF import run_calls as udlf

default_bin_path = udlf.getBinaryPath()
default_config_path = udlf.getConfigPath()

print(default_bin_path)
print(default_config_path)
```
second: define them.

```python
from pyUDLF import run_calls as udlf

# Caminhos de exemplo apenas
udlf.setBinaryPath("/home/usr/Desktop/UDLF/UDLF/bin/udlf")
udlf.setConfigPath("/home/usr/Desktop/UDLF/UDLF/bin/config.ini")

bin_path = udlf.getBinaryPath()
config_path = udlf.getConfigPath

print(bin_path)
print(config_path)

# or
# print(udlf.bin_path)
# print(udlf.config_path)
```


**2) Setting the values for the parameters:**

**3) Execution:**

**4) Results:**





----------------------
## More examples