# **Anaconda Prompt**

`cd Documents\VirtEnv`
`cd TFODCourse`
`activate virtLau`
`jupyter notebook`

# **Python Code in Jupyter Notebook**

* `!pip install --upgrade pyqt5 lxml `  #install packages
* `LABELIMG_PATH = os.path.join('Tensorflow', 'labelimg')`
* `if not os.path.exists(LABELIMG_PATH):
    !mkdir {LABELIMG_PATH}
    !git clone https://github.com/tzutalin/labelImg {LABELIMG_PATH}` #clone labelimg from Github into folder
* `if os.name =='nt':
    !cd {LABELIMG_PATH} && pyrcc5 -o libs/resources.py resources.qrc`
* `!cd {LABELIMG_PATH} && python labelImg.py` #open software up