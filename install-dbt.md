# install dbt core

pre-req:
* python - install stable version of python from https://www.python.org/downloads/windows/
* git for windows

command to install dbt-core:
pip install dbt

_error: pip is not recognised_
_solution : _
_* make sure to add  C:\Users\<username>\AppData\Local\Programs\Python\<Python version>\ and C:\Users\<username>\AppData\Local\Programs\Python\<Python version>\Scripts\ are included in the PATH variable._
_* restart prompt_

### check pip install status:

C:\Users\Prashant>pip --version
pip 24.3.1 from C:\Users\Prashant\AppData\Local\Programs\Python\Python312\Lib\site-packages\pip (python 3.12)



### dbt install again 

C:\Users\Prashant>pip install dbt
Collecting dbt
  Downloading dbt-1.0.0.38.22.tar.gz (3.3 kB)
  Installing build dependencies ... done
  Getting requirements to build wheel ... done
  Preparing metadata (pyproject.toml) ... done
Collecting setuptools>=61.2 (from dbt)
  Using cached setuptools-75.6.0-py3-none-any.whl.metadata (6.7 kB)
Using cached setuptools-75.6.0-py3-none-any.whl (1.2 MB)
Building wheels for collected packages: dbt
  Building wheel for dbt (pyproject.toml) ... done
  Created wheel for dbt: filename=dbt-1.0.0.38.22-py3-none-any.whl size=2157 sha256=1ee0ac77a8cac6967e5bc60cdc0064dabca9d229f770b4f939e269d88e2374dc
  Stored in directory: c:\users\prashant\appdata\local\pip\cache\wheels\1f\26\ee\cf3c673318b918fa7bed73cfb37ecd41bfcb27d0eacc4c13dc
Successfully built dbt
Installing collected packages: setuptools, dbt
Successfully installed dbt-1.0.0.38.22 setuptools-75.6.0

### check dbt install status

C:\Users\Prashant>dbt --version
dbt Cloud CLI - 0.38.22 (1183c2abdb6003083b0fa91fcd89cd5feb25f9f7 2024-11-20T15:49:01Z)



