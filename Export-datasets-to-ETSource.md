To export a dataset from ETLocal to the Energy Transition Model (ETSource):

1. Make sure your ETLocal ``.env`` file contains the correct export root. This either has to be ``EXPORT_ROOT=localhost:3000`` (if you want to export a dataset from your local database) or ``EXPORT_ROOT=beta-local.energytransitionmodel.com``.
2. If you want to export a dataset from your local database, make sure you start your rails server by entering ``rails server -p 3000`` in your terminal (ETLocal folder).
3. Write down the unique ID of the dataset(s) you're interested in. The unique ID can be found by opening a dataset through the ETLocal interface. See screenshot below. You can open ETLocal on your local machine by typing ``http://localhost:3000/`` in your browser.
4. In your terminal (ETLocal folder) run ``rake etsource:export DATASET=<ID1>,<ID2>,<ID3>,...``. The dataset(s) will now appear in your local ETSource folder.
5. Test your dataset(s) and make a pull request on ETSource.

Note that if your dataset on ETLocal contains empty input fields the exporter may return an error.

![Unique dataset ID](https://github.com/quintel/documentation/upload/master/modules/etlocal/wiki/images/20181002_etlocal_dataset_id.png)



