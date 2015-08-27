## 安裝失敗

### http 404

```
Warning in install.packages :
  cannot open: HTTP status was '404 Not Found'
```

1. 重開R session
1. 檢查路徑是否正確（建議從說明網站複製貼上）
1. 重跑
1. 檢查網路
1. 使用分流網站

### 下載錯誤

```
Error in read.dcf(file.path(pkgname, "DESCRIPTION"), c("Package", "Type")) : 
  無法開啟連結
此外: Warning messages:
1: In download.file(url, destfile, method, mode = "wb", ...) :
  downloaded length 14311899 != reported length 28526690
2: In unzip(zipname, exdir = dest) : 從 zip 檔案中解開 1 時發生錯誤
3: In read.dcf(file.path(pkgname, "DESCRIPTION"), c("Package", "Type")) :
  無法開啟壓縮過的檔案 'DSC2015R/DESCRIPTION'，可能的原因是 'No such file or directory'
```

1. 重新執行`source("http://140.112.170.196/R/init.R")`

### Error in install.packages : object 'pkgs.outdated' not found

![](http://i.imgur.com/oScc5oT.jpg)

1. 重開rsession
1. 依照[安裝課程所需套件](https://github.com/TaiwanRUserGroup/DSC2015Tutorial#安裝課程所需套件)安裝套件

### unable to move temporary installation

```
Warning in install.packages :
  unable to move temporary installation ‘C:\Program Files\R\R-3.2.0\library\file1c9813fd1157\DSC2015R’ to ‘C:\Program Files\R\R-3.2.0\library\DSC2015R’
The downloaded binary packages are in
	C:\Users\admin\AppData\Local\Temp\RtmpElKump\downloaded_packages
```

1. 手動安裝
    1. 手動移除`C:\Program Files\R\R-3.2.0\library\DSC2015R`
    1. 手動解壓縮至`C:\Program Files\R\R-3.2.0\library\DSC2015R`

## swirl 課程安裝失敗

```
Installing swirl course for R basic...

| Course installation failed.

Installing swirl course for R ETL

| Course installation failed.

Installing swirl course for R Visualization

| Course installation failed.

There were 27 warnings (use warnings() to see them)
```

1. 請檢查warnings()
1. 如果警告訊息為：

    ```
    1: In file.copy(path, get_swirl_option("courses_dir"), recursive = TRUE) :
      problem creating directory /usr/local/lib/R/site-library/DSC2015R/basic/swirl/DSC2015/R_Basic_Part_5-For: Permission denied
    ```

### 重新安裝swirl

1. `install.packages('swirl', repos = 'http://taiwanrusergroup.github.io/R')`
1. DSC2015R::install_course()

### 更改課程安裝目錄

也可以透過更改swirl的`courses_dir`來解決。例如：

```
swirl::set_swirl_options(courses_dir = getwd())
DSC2015R::install_course()
```

## 套件載入錯誤

### 出處：<https://github.com/TaiwanRUserGroup/DSC2015Tutorial/issues/19>

```
library(DSC2015R)
Loading required package: dplyr
Error in dyn.load(file, DLLpath = DLLpath, ...) : 
無法載入共享物件 '/Library/Frameworks/R.framework/Versions/3.2/Resources/library/dplyr/libs/dplyr.so' ：
dlopen(/Library/Frameworks/R.framework/Versions/3.2/Resources/library/dplyr/libs/dplyr.so, 6): Library not loaded: /Library/Frameworks/R.framework/Versions/3.1/Resources/lib/libR.dylib
Referenced from: /Library/Frameworks/R.framework/Versions/3.2/Resources/library/dplyr/libs/dplyr.so
Reason: image not found
錯誤: package ‘dplyr’ could not be loaded
```

1. 可使用`install.packages('dplyr', repos = 'http://taiwanrusergroup.github.io/R', type = 'source')`自行編譯

## 課程名稱過多或過少

請執行：

```
packageVersion("DSC2015R") # 確認版本是 1.0 或以上
swirl::uninstall_all_courses()
DSC2015R::install_course()
```

## Crash

![](http://i.imgur.com/O4WLSMH.jpg)

1. 如果是mac，可以先執行`install.packages('dplyr', repos = 'http://taiwanrusergroup.github.io/R', type = 'source')`後再嘗試載入DSC2015R


## RStudio (Mac) 無法顯示中文

在 Terminal 裡面輸入`defaults write org.R-project.R force.LANG en_US.UTF-8`，然後重開 RStudio 

出處: [Internationalization of the R.app](https://cran.r-project.org/bin/macosx/RMacOSX-FAQ.html#Internationalization-of-the-R_002eapp)

