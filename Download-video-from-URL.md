To download only one video, You can use `downloadVideoFromURLUsingStreamAtGivenLocation(String url,String downloadedFileName, String downloadFolderLocation)` method. Example:

* Go to http://techslides.com/sample-webm-ogg-and-mp4-video-files-for-html5

There, You can see a few sample urls. 

* I choosed two of them and pasted them into main method. After url, specify the filename, and download destination.

        public static void main(String[] args)  {

            Downloader downloader = new Downloader();
            downloader.setFileLogHandler("%h/VideoDownloaderLogs.log");

            downloader.downloadVideoFromURLUsingStreamAtGivenLocation("http://techslides.com/demos/sample-videos /small.mp4",
                "small.mp4","C:\\Users\\Aleksander\\Desktop");
            downloader.downloadVideoFromURLUsingStreamAtGivenLocation("http://techslides.com/demos/sample-videos/small.3gp",
                "small.3gp","C:\\Users\\Aleksander\\Desktop");
        }

* In my case two videos were downloaded to my desktop