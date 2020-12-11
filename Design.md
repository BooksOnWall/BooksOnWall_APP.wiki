Let's talk about design !
## How to use image in react-native 

### Images for the app design and ui: the react-native way

Create a folder inside the folder assets and copy your images in it 

Exemple with intro images:

```
assets/intro/
├── bow-slider-bg_c01.jpg
├── bow-slider-bg_c02@2x.png
├── bow-slider-bg_c02.jpg
├── bow-slider-bg_c03.jpg
├── bow-slider-bg_c04.jpg
└── index.js
```
Create in your folder a index.js file ex:
```
export const Images = {
   image1: require('./bow-slider-bg_c01.jpg'),
   image2: require('./bow-slider-bg_c02.jpg'),
   image3: require('./bow-slider-bg_c03.jpg'),
   image4: require('./bow-slider-bg_c04.jpg'),
 };

```
Now in your function or class component your just have to import it 

```
import { Images } from 'path to /assets/intro';

```

And to use it :

=> in object:
```
const slides = [
  {
    key: 'p1',
    title: I18n.t("Welcome","Welcome"),
    text: I18n.t("Invite","We invite you to explore a story."),
    image: Images['image1'],
    backgroundColor: '#59b2ab',
  },
```

=> in component or render :
```
  <View style={styles.slide}>
    <Image source={Images['image1']} style={{width: '100%', height: '100%'}}>
  </View>
```
## use Flexbox
[Documentation](https://facebook.github.io/react-native/docs/flexbox)

## Use StyleSheet.create no css 
Define your stylesheet in your component 
```
const styles = StyleSheet.create({
  mainContent: {
    flex: 1,
    alignItems: 'center',
    backgroundColor: 'transparent',
    justifyContent: 'space-around',
  },
  text: {
    color: 'black',
    backgroundColor: 'transparent',
    textAlign: 'center',
    paddingHorizontal: 16,
  },
  title: {
    fontSize: 22,
    color: 'black',
    backgroundColor: 'transparent',
    textAlign: 'center',
    marginBottom: 16,
  }
});
```
Use it in your rendered components 
```
<View style={styles.slide}>
    <ImageBackground source={item.image} style={{width: '100%', height: '100%'}}>
        <Text style={styles.title}>{item.title}</Text>
        <Text style={styles.text}>{item.text}</Text>
    </ImageBackground>
</View>
```
## Create your font icons
[Documentation ](https://www.reactnative.guide/12-svg-icons-using-react-native-vector-icons/12.1-creating-custom-iconset.html)

[Other Method: Fontello](https://fontello.com/)

[Optimization: "Preparing and Exporting SVG Icons in Sketch" ](https://medium.com/sketch-app-sources/preparing-and-exporting-svg-icons-in-sketch-1a3d65b239bb)

[Android SVG to VectorDrawable](http://inloop.github.io/svg2android/)

[SVGO-compressor](https://github.com/sketch-hq/svgo-compressor)


### Troubelshooting:
> [Icons missing] (https://github.com/troublediehard/magento-react-native/issues/143#issuecomment-691350476)


## Custom fonts 
[Documentation](https://medium.com/@mehran.khan/ultimate-guide-to-use-custom-fonts-in-react-native-77fcdf859cf4)

* Use OTF, convert > https://convertio.co/es/ttf-otf/

## react-native-drawer
used for tablet and landscape mode 

[Documentation](https://github.com/root-two/react-native-drawer#usage)

## use ThemeProvider to create external themes with react-native-elements
[Customization](https://react-native-elements.github.io/react-native-elements/docs/customization.html)
## react-native-elements 
[Documentation:](https://react-native-elements.github.io/react-native-elements/)
## react-native image
[documentation](https://facebook.github.io/react-native/docs/image)

## react-native application icon launcher 
[documentation](https://github.com/bamlab/react-native-make)

## react-native splash screen
[documentation](https://github.com/crazycodeboy/react-native-splash-screen)
### react-native set-splash
[documentation] (https://github.com/bamlab/react-native-make/blob/master/docs/set-splash.md)

## react-native-app-intro-slider
[documentation](https://github.com/Jacse/react-native-app-intro-slider)

## react-native set-icon
[documentation] (https://github.com/bamlab/react-native-make/blob/master/docs/set-icon.md)

## react-native-svg
