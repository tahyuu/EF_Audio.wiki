## 1, How to install ffmpeg in centos7.0
```
安装EPEL Release，因为安装需要使用其他的repo源，所以需要EPEL支持:
yum install -y epel-release
#如果出现缺少Code提示，可以：

sudo rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-7
#安装完成之后，可以查看是否安装成功
yum repolist
安装Nux-Dextop源

#导入一个Code
sudo rpm --import http://li.nux.ro/download/nux/RPM-GPG-KEY-nux.ro
#安装nux-dextop 源
sudo rpm -Uvh http://li.nux.ro/download/nux/dextop/el7/x86_64/nux-dextop-release-0-1.el7.nux.noarch.rpm
#查看repo源是否安装成功
yum repolist
yum安装ffmpeg:

yum install -y ffmpeg
安装完成后检查ffmpeg 版本:

ffmpeg -version

```

### 3, How to transfer MP4 to mp3.

```
ffmpeg -i video.mp4 -vn  -acodec libmp3lame -ac 2 -qscale:a 4 -ar 48000  audio.mp3
```

### 4, Tampermonkey istall in firefox

### 5, the Download LRC code.

```javascript
// ==UserScript==

// @name           Download LRC

// @namespace      http://corporate.ef.com/

// @include        *

// @require        http://code.jquery.com/jquery.js

// ==/UserScript==

var totalStr=''

var befStr=''

var aftStr=''

var startTime='00:00'

var endTime=''

$(function() {

   function show(){

    if ($(".mejs-subtitles-content").text())

    {

        //alert("ready");

        //alert ($(".mejs-subtitles-content").html())

        //startTime=$(".mejs-currenttime").text().substr(0,5)

        aftStr= $(".mejs-subtitles-content").text();

        if (befStr!=aftStr)

        {
            //alert(startTime)

            endTime=$(".mejs-currenttime").text().substr(0,5);

            if (befStr!="")
            {
                totalStr=totalStr+"\["+startTime+"\]\["+endTime+"\]"+befStr+"\n";
                startTime=$(".mejs-currenttime").text().substr(0,5);
            }
            befStr=aftStr
        }

    }

   }

setInterval(show,500);

var r= $('<input id="button1" type="button" value="GET LRC"/>');

$("body").append(r);

$("#button1").click(function(){

//totalStr=totalStr+befStr+"\n"
//endTime=$(".mejs-duration").text().substr(0,5);
totalStr=totalStr+"\["+startTime+"\]\["+endTime+"\]"+befStr+"\n";

alert(totalStr);

totalStr=''

});

});

``` 