## Conversion of Youtube Category Id to Category Title
link to relavent api doc : https://developers.google.com/youtube/v3/docs/videoCategories

- Youtube returns categoryId in number when requesting video meta data
- Users of Stop Streaming Video will use String name of the categories
- The api server has to map categoryId to it's name in order to verify watch
- An naive approach would be to make another youtube api to retrieve category meta data using categoryId
  - however that would result in slow latency and be a waste of api quota
  - a better approach would be to cache category names beforehand and use them to translate id to name
- category name differs depending on the language. However, the meaning is kept the same as categoryId is the unique identifier of a category
- youtube api ref does not mention whether title of a category can change, so It'll be assumed immutable
- in memory cache can be made at start up in order to reduce quota usage
- there is a difference in the number of video categories that can be accessed depending on the region code
  - for example KR has 31 categories where US has 32
