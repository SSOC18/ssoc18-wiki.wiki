# Welcome to the wiki of Shadi's Summer of Code 2018!


### Internships are supposed to be fun, educational, and productive.

<span title="Shadi's Summer of Code 2018"><u>SSOC18</u></span> is an internship event run by [me](http://shadiakiki1986.github.io/) to introduce students to real-world problem solving in data science


I shamelessly copied the title idea from [Google Summer of Code](https://summerofcode.withgoogle.com/).


## Requirements

In order to achieve a successful milestone in your assigned project in 2 months, a *medium* level of programming is required. If you don't think you have that, and if you're still interested in getting into programming, you could take a few online courses to practice a popular programming language like "python". An example online course on coursera.org is [Python for Everybody Specialization](https://www.coursera.org/specializations/python) (*Gain new insights into your data . Learn to apply data science methods and techniques, and acquire analysis skills*). A more advanced course would be [Applied Data Science with Python Specialization](https://www.coursera.org/specializations/data-science-python) (*Gain new insights into your data . Learn to apply data science methods and techniques, and acquire analysis skills*).

Once you're done, drop me an email and we can pick it up from there.

### If you'd like to participate ...
- Sign up on [github.com](https://github.com/)
- Create [a new issue](https://github.com/teamshadi/ssoc18/issues) on this repository. Answer the questions that show up in the issue template. The issue will be used to give you tasks to accomplish and to get updates from you.
- Log in on the [jupyterhub server](http://ssoc18.teamshadi.net:8000) to manage and run your project's code. You should receive (by email) a username/password to log in.
- For each assigned task, communicate back with me on the same github issue that you initially created. Feel free to use it to tell me if you finished the task or if you need help.


### Jupyterhub server specs

Main programs
- [Python 3](https://www.python.org/): programming language
- [postgresql](https://www.postgresql.org/): database server, running on `localhost:5432`
- [tshark](http://wireshark.org/): console UI
- [golang](https://golang.org/): programming language

[Python 3](https://www.python.org/) libraries:
- [pandas 0.23](http://pandas.pydata.org/): matrix manipulation
- [pandas-datareader](https://pandas-datareader.readthedocs.io/en/latest/): remote data access for pandas
  - since incompatible with pandas==0.23, use the below [workaround](https://stackoverflow.com/questions/50394873/import-pandas-datareader-gives-importerror-cannot-import-name-is-list-like#comment87850508_50415484)
```
pd.core.common.is_list_like = pd.api.types.is_list_like
import pandas_datareader as web
pdr.get_data_fred('GS10')
```
- [numpy](http://www.numpy.org/): more general numerical manipulation
- [sklearn](http://scikit-learn.org/stable/): simple machine learning
- [keras](https://keras.io/): deep learning on top of tensorflow
- [tensorflow](https://www.tensorflow.org/): deep learning
- [matplotlib](https://matplotlib.org/): plotting
- [seaborn](https://seaborn.pydata.org/): plotting
- [statsmodels](http://www.statsmodels.org/stable/index.html): time-series analysis
- [h5py](https://www.h5py.org/): h5 file format in which keras models are saved. Can be used for other data saving
- [quickfix](http://www.quickfixengine.org/) python library: Fix Engine Library
- [scrapy](https://doc.scrapy.org): an application framework for crawling web sites and extracting structured data
  - required `sudo apt-get install libssl-dev` and `sudo pip3 install -U service_identity`
- [flask](http://flask.pocoo.org/): web micro-framework
  - required `sudo apt-get install python3-tk`
- [tradingeconomics](http://docs.tradingeconomics.com/#introduction): exchange rates, stocks, indexes, bonds and commodity prices
- [Django](https://docs.djangoproject.com/)

The following port numbers are open in the firewall:
- 5000
- 5002

### Address

- [Here](https://goo.gl/maps/JkDQf5529iE2) is the google maps pin of the office.
- The parking lot is around 100 meters before the office along Sayde Street (facing SGBL)


### Periodic meetups

Aside from your decision on whether to work from the office or remotely, meetups in the office are scheduled at

| i | Day | Time | Subject |
| - | --- | ---- | ------- |
| t0 | Monday, July 2nd | 15:00 - 16:00 | welcome |
| t0 + 2 weeks | Monday, July 16th | 15:00 - 16:00 | just checking if all is ok |
| t0 + 5 weeks | Monday, August 6th | 15:00 - 16:00 | half-way there |
| t0 + 8 weeks | Monday, August 27th | 15:00 - 16:00 | wrapping up |
| t0 + 9 weeks | Friday, August 31st | 15:00 - 16:00 | good bye |

### FAQ

#### Q1. What are the required attendance working hours? Where is the office to which I'm supposed to check in/out?

A1. There are no required working hours. You don't need to come into the office. You can work at your own pace from anywhere you want. Of course, you're also welcome to come into my office and work from here. We have an ok coffee machine :coffee:. Check the address link above


#### Q2. Is this a paid internship?

A2. Yes. A stipend will be provided at the end of each of July and August depending on how much you accomplish. Each task will have an `estimated number of shadi hours` attached to it :sunglasses: . This is the number of hours that I estimate it would take *me* to finish the task. At the end of the month, you will receive `stipend = estimated number of shadi hours  x  10 USD per hour`. An average student working on tasks Monday through Friday from 8 to 5 would be able to accomplish around `80 shadi hours` worth of tasks for the whole month, which would evaluate to 800 USD.


#### Q3. When does the internship start and end?

A3. It starts on July 1 and ends on August 31


#### Q4. What if I have more questions?

A4. Submit a new issue [here](https://github.com/teamshadi/ssoc18/issues) and ask away. We can also agree on a meeting time for you to come into the office and ask.