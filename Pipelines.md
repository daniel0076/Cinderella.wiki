# Cinderella Pipelines

Cinderella Pipelines 用於輔助取得對帳單檔案以供後續 Cinderella 分析

##### 目錄 
+ [Mail Downloader](#mail-downloader)  

## Mail Downloader

從 EMail 下載對帳單檔案 (POP3)

### Usage

```python
# in Cinderella/pipelines
> python downloader.py -c [CONFIG]

# 從 command line 傳入 username/password
> python downloader.py -c [CONFIG] --username [USERNAME] --password [PASSWORD]
```

### Configuraion
[範例 config](https://github.com/daniel0076/Cinderella/tree/main/pipelines/configuration)

#### 一般設定
+ `output_directory`: 檔案輸出目錄(必填)
+ `server`: POP3 server
+ `username`: POP3 信箱帳號 (留空則需由 command line arguments 傳入)
+ `password`: POP3 信箱密碼 (留空則需由 command line arguments 傳入)
+ `source`: 見下方「對帳單來源設定」

#### 對帳單來源設定

+ `identifier`: 戶頭辨識字
+ `enabled`: 是否啟用
+ `statements`: 對帳單搜尋條件
  + `type`: 類型，需配合 Cinderella 定義，目前有 `bank`, `creditcard`, `receipt` 三種
  + `subject_regex`: 主旨 regex 過濾。`.*` 為接受所有主旨
  + `attachment_regex`: 附件檔名 regex 過濾。`.*` 為下載所有附件
  + `valid_senders`: 寄件人過濾，可輸入多組來源
         
### 輸出
+ 輸出檔案資料夾格式為：`[output_directory]/[identifier]/[type]/[8byte檔案hash]_[附件檔名]`
+ 比如：`/download/koko/bank/3ad031fc_對帳單.pdf`
