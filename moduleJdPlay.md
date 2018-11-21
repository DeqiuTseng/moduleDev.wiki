### 模块

**注意：**在测试接口前请检查设备是处于开启并连接局域网状态，确保手机端和设备端处于同一个局域网内。

## 模块加载及初始化

模块初始化方法会自动连接当前局域网online在线设备，注意一定要判断code = true,否则其它接口调用不成功

```
apiready = function(){
moduleJdPlay = api.require('moduleJdPlay');
moduleJdPlay.init(function(ret) {
   if (ret.code == true) {// true初始化成功，false初始化失败

   }});
```

## 获取设备列表

```
moduleJdPlay.deviceInfoList({
}, function(ret) {
  if (ret) {
     ret.code //true成功,false失败
     ret.deviceInfoList //设备列表数据
  }
});
```

## 设置当前设备
如果deviceInfoList返回的设备只有一台会自动连接，无需调用此接口，如果deviceInfoList查询到的设备多台可以设备选中的设备

```
moduleJdPlay.setCurrentDevice({
 uuid:"设备uuid" //设备uuid 是通过deviceInfoList获取到的
}, function(ret) {
  if (ret) {
     ret.code //true成功,false失败
  }
});
```

## 获取当前连接的设备信息
```
moduleJdPlay.currentDeviceInfo({
}, function(ret) {
  if (ret) {
     ret.code //true成功,false失败
     ret.currentDeviceInfo //设备信息
  }
});
```

## 获取类别

获取当前播放歌曲类别在 歌曲列表 当中有

## 获取歌曲列表
```
moduleJdPlay.getPlayList({
}, function(ret) {
  if (ret) {
     ret.code //true成功,false失败
     ret.playList //播放列表数据
  }
});
```
## 获取歌曲信息

```
moduleJdPlay.songInfo({}, function(ret) {
 if (ret) {
     ret.songName //歌曲名称
     ret.singerName //歌手名称
  }
});
```
## 上一首
```
moduleJdPlay.prev()
```

## 下一首
```
moduleJdPlay.next()
```

## 播放暂停(切换)
```
moduleJdPlay.togglePlay({}, function(ret) {
 if (ret) {
     ret.status //true 播放,false 暂停
  }
});
```
## 获取音量
在初始化成功时进行注册音量获取，获取到初始值会进行回调。
```
moduleJdPlay.init(function(ret) {
    	if (ret.code == true) {
               moduleJdPlay.registerVolumeObserver({}, function(ret) {
    			if (ret) {
        		        alert('获取音量' + JSON.stringify(ret));
    				}
			});
    		}
	});
}
```

## 设置音量
```
function changeVolume(){
	moduleJdPlay.changeVolume({
                   volume:4 //音量值
	});
}
```




