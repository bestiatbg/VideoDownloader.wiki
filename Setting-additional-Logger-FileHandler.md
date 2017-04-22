If You want to have logs stored in a file, You can simply add it to VideoDownloader


    public static void main(String[] args)  {

        Downloader downloader = new Downloader();
        downloader.setFileLogHandler("%h/VideoDownloaderLogs.log");

    }

Where %h is a value of Your system.home property, and VideoDownloaderLogs.log is the name of the file