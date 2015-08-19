FAQ:

## 安裝失敗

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

可以透過更改swirl的`courses_dir`來解決。例如：

```
swirl::set_swirl_options(courses_dir = getwd())
DSC2015R::install_course()
```