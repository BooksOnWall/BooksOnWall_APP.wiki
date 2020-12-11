# ViroVideo
prerequisite:

=> [Scene navigation documentation](https://docs.viromedia.com/docs/scene-navigation)

=> [Tracking and anchors documentation](https://docs.viromedia.com/docs/ar-tracking-and-anchors)

=> [Camera documentation](https://docs.viromedia.com/docs/camera)

=> [Lights documentation](https://docs.viromedia.com/docs/3d-scene-lighting)

=> [Sound documentation](https://docs.viromedia.com/docs/audio)

=> [Assets documentation](https://docs.viromedia.com/docs/importing-assets)

=> [Image recognition documentation](https://docs.viromedia.com/docs/ar-image-recognition)


how to use it: [ViroVideo documentation](https://docs.viromedia.com/docs/video)


## load it 
```
import {
  ViroConstants,
  ViroARScene,
  ViroARImageMarker,
  ViroVideo,
  ViroARTrackingTargets,
  ViroAmbientLight
} from 'react-viro';
```

## Component attributes 
```
<ViroVideo 
              ref={VIDEO_REF}
                source={require('../../assets/test_video.mp4')} //if file is inside the bundled app
              or 
                source={{uri:'file:///sdcard/path to BooksOnWall/assets/test_video.mp4'}} //if file is outside 
              style={{flex: .8}}
              paused={!this.state.playVideo}
              onUpdateTime={this._onUpdateTime}
              onClick={() => this.setState({ playVideo: !this.state.playVideo })}/>
```
## Video alpha layer 
to get the transparence from the video you need to define chromaKey as material 
```
ViroMaterials.createMaterials({
         chromaKeyFilteredVideo : {
           chromaKeyFilteringColor: "#00FF00"
         },
       });
```
And then later in your render:
```
    <ViroVideo
        ...
        materials={["chromaKeyFilteredVideo"]}
    />
   
```

## 3D positionning
![3d positioning](https://git.pulsar113.org/BooksOnWall/BooksOnWall/src/0a2bfa966b6c34671b4046ab3ebca6f578158517/wiki/3D-positions.png)
## Video texture 


## Using ViroARScene Component 

```
<ViroARScene onTrackingUpdated={this._trackingUpdated} >
  <ViroARPlane>
    <ViroBox position={[0, .5, 0]} />
  </ViroARPlane>
</ViroARScene>
```

[ViroARScene documentation](https://docs.viromedia.com/docs/viroarscene) 

## Inside ViroARPlane
```
<ViroARPlane minHeight={.5} minWidth={.5} alignment={"Horizontal"}>
  ViroVideo  height={videoHeight} width={videoWdith} paused={false} loop={true} 
            source={{uri:'file:///path to BooksOnWall/assets/test_video.mp4'}}}}>
</ViroARPlane>
```
[ViroARPlane documentation](https://docs.viromedia.com/docs/viroarplane)

## Inside ViroARImageMarker 
use this when you want to insert and play a video inside an image or object tracked by the camera 

```
<ViroARScene onTrackingUpdated={this.onInitialized}>
        <ViroARImageMarker target={"targetOne"} >
            <ViroVideo
              source={{uri: this.state.videoPath}}
              dragType="FixedToWorld"
              onDrag={()=>{}}
              visible={true}
              loop={this.state.videoLoop}
              position={[0,-.1,0]}
              rotation={[-90,0,0]}
              opacity={1}
              materials={["chromaKeyFilteredVideo"]}
            />
        </ViroARImageMarker>
      </ViroARScene>
```

[ViroARImageMarker documentation](https://docs.viromedia.com/docs/viroarimagemarker)

## Inside ViroNode
use ViroNode to position your video anyplace you want 

```
<ViroNode position={[x, y, z]} width={wdt} height={hgt}>
     <ViroVideo
              source={{uri: this.state.videoPath}}
              dragType="FixedToWorld"
              onDrag={()=>{}}
              visible={true}
              loop={this.state.videoLoop}
              position={[0,-.1,0]}
              rotation={[-90,0,0]}
              opacity={1}
              materials={["chromaKeyFilteredVideo"]}
            />
 </ViroVideo>
</ViroNode>
```
[ViroNode documentation:](https://docs.viromedia.com/docs/viroview) 
## Inside ViroFlexView
```
<ViroFlexView position={[x, y, z]} width={wdt} height={hgt}>
     <ViroVideo
              source={{uri: this.state.videoPath}}
              dragType="FixedToWorld"
              onDrag={()=>{}}
              visible={true}
              loop={this.state.videoLoop}
              position={[0,-.1,0]}
              rotation={[-90,0,0]}
              opacity={1}
              materials={["chromaKeyFilteredVideo"]}
            />
 </ViroVideo>
</ViroFlexView>
```
[ViroFlexView documentation](https://docs.viromedia.com/docs/viroflexview)

### Known issues

=> [ViroVideo BufferStart and End not being called](https://github.com/viromedia/viro/issues/724)

=> [[Android] Pause in video loop](https://github.com/viromedia/viro/issues/697)

=> [ViroVideo continues to play when scene is unmounted](https://github.com/viromedia/viro/issues/645)

=> [Multiple Markers with video play only the one is detected](https://github.com/viromedia/viro/issues/580)

