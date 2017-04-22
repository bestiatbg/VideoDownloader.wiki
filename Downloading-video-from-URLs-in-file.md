To download all video under URLs saved in file 

    public static void main(String[] args)  {

        Downloader downloader = new Downloader();
        downloader.setFileLogHandler("%h/VideoDownloaderLogs.log");

        downloader.readURLsFromFile("C:\\Users\\Aleksander\\Desktop\\**generated_urls.txt**");
        downloader.downloadedFileTemplate = "my_video_%s.mp4";
        downloader.downloadFolderLocation = "C:\\Users\\Aleksander\\Desktop";
        for(URL url : downloader.videoURLs){
            downloader.downloadVideoFromURLUsingStreamUsingTemplate(url);
        }
    }

As a result, if no exception occure, as many videos as urls saved in file **generated_urls.txt** will be downloaded to **downloadFolderLocation** and saved with name pattern **downloadedFileTemplate** ex. my_video_01.mp4 , my_video_02.mp4 etc.