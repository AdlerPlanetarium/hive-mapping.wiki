1. Navigate to EpiCollect's project data page (ex. http://epicollectserver.appspot.com/listEntries?projectKey=ahZzfmVwaWNvbGxlY3RzZXJ2ZXItaHJkchQLEgdQcm9qZWN0GICAgKCSsKsLDA)

2. Use the tool to generate the data URL at http://hive.adlerplanetarium.org.s3-website-us-east-1.amazonaws.com/epicollect-data-link/.

3. Navigate to the CartoDB dataset page at https://CARTO_USERNAME.cartodb.com/dashboard/datasets. Click "New Dataset" and paste the output URL from the tool above into the input provided. Make sure to specify an update interval.

Setting up an auto-update interval means you never have to manually move data from EpiCollect to CartoDB to produce new maps. CartoDB will automatically fetch data at the specified interval and keep it's database up to date.