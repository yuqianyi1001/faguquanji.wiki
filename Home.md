### 我是如何制作电子书的？
来源为：https://ddc.shengyen.org/?doc=main

或：《法鼓全集光碟版》网上链接已无效。

使用[Sigil](https://sigil-ebook.com/)制作的epub格式。

使用[Calibre](https://calibre-ebook.com/)转换成mobi和pdf格式。

### Kobo上显示有问题，字体重叠在一起了。

解决办法：打开Sigil打开epub文件，找到Styles里面的找到MDDC-2.css文件，找到第10，38行，删除line-height:26px部分，然后重新保存。
记得无比保持css格式正确。

