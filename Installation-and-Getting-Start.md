# Installation and Getting Start

### 1 Anaconda

#### 1.1 Why we would like to install Anaconda?

Anaconda has a bunch of packages including lots of Python libraries, such as Numpy, Matplotlib and PyQt. It also contains Jupyter (aka iPython Notebook 3).  For more information of Jupyter, Please check “3. Jupyter”


#### 1.2 How to install?

First, we need to make sure your computer is running a 64-bit Operating System, since we need to install another library called Praxes separately and it requires 64-bit Operating System. Also, Praxes only supports Python (version 2.6.x or 2.7.x)

Then, please download and install Anaconda **64-bit** with **Python 2.7**:  https://www.continuum.io/downloads

---

### 2. Praxes
#### 2.1 Why we need to install Praxes separately?

Some of the Python scripts need to use praxes.io, which doesn’t include in the original Anaconda installation package. So, we need to install Praxes package (library) separately.

#### 2.2 Install Praxes

Based on the instruction form https://anaconda.org/praxes/praxes, the command to install Praxes is:

`conda install -c praxes praxes=0.7.1`. 

- “0.7.1” is the version number, so please make sure you get the newest version of Praxes.

- when you see `Proceed <[y]/n>?`, type `y`

- For **Windows**, please make sure your account has the administrator right at first, and then you need to open run command prompt (cmd.exe) as administrator.

![](https://github.com/Beamlines-CanadianLightSource/SGM-Beamline/blob/master/doc/img/cmd_admin.png)

#### 2.3 More information about Praxes
Please check Praxes documentation:  http://praxes.readthedocs.io/en/latest/index.html

--

### 3. Jupyter

#### 3.1 Jupyter's Pros

- Support for interactive data visualization and use of GUI toolkits.
- Flexible, embeddable interpreters to load into your own projects.
- Easy to use, high performance tools for parallel computing.

![](https://ipython.org/_images/ipy_0.13.png)

#### 3.2 How to run Jupyter
a. In Command Line or Terminal, go to the directory that stored your iPython notebook files (.ipynb)

`cd dir-name`

b. Run Jupyter Notebook

`jupyter notebook`

c. In a web browser, go to the following URL

`http://localhost:8888/`

#### 3.3 More Information about Jupyter
Please check Jupyter official website:  http://jupyter.org/