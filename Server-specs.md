### Hardware

AWS t2.2xlarge

### Jupyterhub server specs

Main programs
- [Python 3](https://www.python.org/): programming language
- [postgresql](https://www.postgresql.org/): database server, running on `localhost:5432`
- [tshark](http://wireshark.org/): console UI
- [golang](https://golang.org/): programming language
- [rabbitmq](https://www.rabbitmq.com/): message broker
- [mongodb](https://www.mongodb.com/): NoSQL database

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
- ... (type `pip3 freeze` in the terminal for a full list)

The following port numbers are open in the firewall:
- 22: ssh
- [80](http://ssoc18.teamshadi.net:80): nginx
- [4321](http://ssoc18.teamshadi.net:4321): [adminMongo](https://github.com/mrvautin/adminMongo) (password-protected)
- [5000](http://ssoc18.teamshadi.net:5000): ...
- [5002](http://ssoc18.teamshadi.net:5002): Fatme / flask app / reconciler
- [5004](http://ssoc18.teamshadi.net:5004): ...
- [5005](http://ssoc18.teamshadi.net:5005): MickMek / django app / ...
- [8000](http://ssoc18.teamshadi.net:8000): used for serving jupyterhub (password-protected)


### MS Windows server specs

- python3
- [pipenv](https://github.com/pypa/pipenv): python environment management
- Interactive Brokers TWS
- IB TWS API (python included)
  - `C:\TWS API\src\examples\python`