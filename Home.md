Welcome to the DownloadManagerPlus wiki!

این کتابخانه برای استفاده راحتتر و سریعتر از امکانات دانلود منیجر اندروید تهیه شده است.
بوسیله این کتابخانه می توانید در هنگام دانلود درصد آنرا دریافت کنید و همچنین امکان کنسل کردن دانلود و چند امکان دیگر نیز وجود دارد.

دانلود کردن:

    Downloader downloader = new Downloader(context, downloadManager, url)
         .setListener(listener)
         .saveDownloadHistory(downloadId)
         .setDestinationDir(path, fileName)
         .setNotificationTitle(notificationTitle));

    downloader.start();

کنسل کردن دانلود:
  
    downloader.cancel(downloadId);

تشخیص وضعیت دانلود:
 
    downloader.getStatus(downloadId)

وضعیت های دانلود بصورت زیر می باشند:

    DownloadStatus.SUCCESSFUL
    DownloadStatus.PAUSED
    DownloadStatus.PENDING
    DownloadStatus.FAILED
    DownloadStatus.CANSELED
    DownloadStatus.RUNNING
    DownloadStatus.NONE

downloadManager دانلود منیجر اندروید می باشد.

downloadId یک مشخصه یکتا می باشد که توسط آن دانلود مورد نظر شناسایی می شود.