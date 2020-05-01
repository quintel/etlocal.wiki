To export a dataset from ETLocal to the Energy Transition Model (ETSource):

1. Make sure your ETLocal ``.env`` file contains the correct export root. This either has to be ``EXPORT_ROOT=localhost:5000`` (if you want to export a dataset from your local database) or ``EXPORT_ROOT=beta-local.energytransitionmodel.com``.
2. If you want to export a dataset from your local database, make sure you start your rails server by entering ``rails server -p 5000`` in your terminal (ETLocal folder).
3. Write down the unique ID of the dataset(s) you're interested in. The unique ID can be found by opening a dataset through the ETLocal interface. See screenshot below. You can open ETLocal on your local machine by typing ``http://localhost:5000/`` in your browser.
4. In your terminal (ETLocal folder) run ``rake etsource:export DATASET=<ID1>,<ID2>,<ID3>,...``. Optionally, you can include ``TIME_CURVES_TO_ZERO=true``. This will set the ``time_curves`` on ETSource to zero, rather than using a scaled version of the parent dataset. This only works for regions that are not yet on ETSource.
5. The dataset(s) will now appear in your local ETSource folder. Test your dataset(s) and make a pull request on ETSource.

**Remarks:**
* If your dataset on ETLocal contains empty input fields the exporter may return an error.
* Each ETLocal region has a parent dataset. This parent dataset is used when exporting an ETLocal dataset to ETSource to scale certain values, add information not in ETLocal (such as curve data, real estate data etc.) and to run certain sparse graph queries. For each ETLocal dataset, the parent dataset is derived from the region's ``country`` (specified in the ETLocal database) and the dataset's year. E.g. a Dutch region with a 2017 dataset on ETLocal will have ``nl2017`` as parent dataset. The export will show which parent set it is using. If the parent dataset does not exist on ETSource, the export will default to using the sets country, in this case ``nl``. You can create a missing parent dataset with the ``mimick_full_dataset`` rake task on ETSource.
* If you would like to use custom curves on ETSource (e.g. region specific solar curves), you can simply overwrite the symlinked curves on ETSource with curves of your choice. When exporting the dataset again from ETLocal (e.g. to update some energy data), the custom curves will not be overwritten.

![Unique dataset ID](https://github.com/quintel/documentation/blob/master/modules-docs/etlocal/images/wiki/20181002_etlocal_dataset_id.png)



