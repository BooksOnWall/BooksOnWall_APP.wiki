# Portals
## Introduction 

[How to build AR Portals](https://blog.viromedia.com/how-to-build-ar-portals-in-5-mins-w-react-native-viro-ar-b939850def94)



## PortalScene 
[Documentation: ](https://docs.viromedia.com/docs/viroportalscene)

```
<ViroScene>
  <ViroPortalScene position={[0, -1, 0]}>
    <ViroPortal position={[0, 0, -1]} scale={[.5, .5, .5]}>
      <Viro3DObject source={require('./res/portalFrame.obj')} type="OBJ"/>
    </ViroPortal>
    ...
  </ViroPortalScene>
  ...
</ViroScene>
```

## Portal 
[Documentation: ](https://docs.viromedia.com/docs/viroportal)
```
<ViroPortalScene>
  <ViroPortal position={[0, 0, -1]} scale={[.5, .5, .5]}>
    <Viro3DObject source={require('./res/portalFrame.obj')} type="OBJ"/>
  </ViroPortal>

  ...

</ViroPortalScene>
```

## 360 Video 
[Documentation : ](https://docs.viromedia.com/docs/viro360video-1)

```
<Viro360Video
    source={require("./video/myvideo.mp4")}
    onFinish={this._onFinish}
    onUpdateTime={this._onUpdateTime}
    onError={this._videoError}
    loop={true}
    paused={false}
    volume={1.0} />
```

## 360 Image
[Documentation :](https://docs.viromedia.com/docs/viro360image)

```
<Viro360Image
    source={require("./res/myimage.png")}
    rotation={[0, 45, 0]}
    format="RGBA8"
    onLoadStart={this._onLoadStart}
    onLoadEnd={this._onLoadEnd}
    onError={this._onError} />
```
