### 基本規則

* 文件名即文章的URL名，也是文章的ID
* 文件創建時間為文章標題
* 文件內容，即文章正文

### 修改文章的發表時間

在文件內單獨一行進行聲明，格式如下

    Date: 2012-10-25 12:22
    
    然後開始寫正文...

或者

    你好我是傳說中的正文...

    Date: 2012/10/25 12:22


### 文章的屬性（metadata)

屬性標註格式:

    any_key1: value1
    any_key2: value2
    
    正文開始

### 幾個特殊屬性

**Type**

這個是表示文件以文章還是頁面形式顯示。默認值為post，即為文章。如果設置成page，則標記此文件為頁面。

**Status**

這個是表示文章的狀態的，默認的是public。日誌列表內輸出的都是public屬性的文章。

如果使用draft則是不能通過任何的方式被訪問到。

**Title**

默認情況下，會取文件創建時間作為文章的標題，但是如果有聲明Title的，則會取Title對應的值。

註： 如果沒有聲明Title，並且文章內只有一個H1（HTML的標籤，MarkDown語法中可以通過# Head得到）標記的話，則會取H1標籤作為標題，並且正文不包含H1標籤。

**Tags**

聲明Tags，可以給文章增加標籤。

    Tags: Words Toghter, Words2 

**Category**
聲明Category，可以給文章增加分類。

    Category: Life, Stream

註：當文章存在`type: page`時，Category參數將無效

**Template**

這個參數可以為頁面自定義模板，如果自定義的模板不存在，則調用默認的`page.html`

    Template: archive

### 插入圖片

格式如下：

     ![圖片不顯示時的文本](/圖片的/地址/中間不能有空格.jpg)

註: 這是MarkDown的語法。

### 文章類型支持的後綴名

文章的文件名，其後綴支持.txt .md .markdown .html .mk各種純文本格式。

Fork from https://github.com/lizheming/PMBlog/wiki/%E5%86%99%E4%BD%9C%E8%A7%84%E5%88%99