### 模块

## 模块加载及初始化

模块初始化方法会自动连接当前局域网online在线设备
```
apiready = function(){
moduleJdPlay = api.require('moduleJdPlay');
moduleJdPlay.init(function(ret) {
   if (ret.code == true) {// true初始化成功，false初始化失败

   }});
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



