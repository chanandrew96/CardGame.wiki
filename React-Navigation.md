# React Navigation
## [react-native-screens]  
### Install dependencies  
- Expo managed project ```npx expo install react-native-screens react-native-safe-area-context```  
- Bare React Native project ```npm install react-native-screens react-native-safe-area-context```  

### Wrapping application in NavigationContainer
```
import { NavigationContainer } from '@react-navigation/native';
...
<NavigationContainer>{/* Rest of your app code */}</NavigationContainer>
```  

## [Native-stack]  
### Install library  
```npm install @react-navigation/native-stack```  

### Creating a native stack navigator  
```
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
...
const Stack = createNativeStackNavigator();
...
<NavigationContainer>
  <Stack.Navigator>
    <Stack.Screen name="Home" component={HomeScreen} />
  </Stack.Navigator>
</NavigationContainer>
```

### Options  
- Header title (options={{ title: 'Overview' }})  
```
<Stack.Screen
  name="Home"
  component={HomeScreen}
  options={{ title: 'Overview' }}
/>
```  

## [Navigating]
### Implement navigation
- Add navigation object on function item ```function HomeScreen({ navigation }) {```
- Navigation button  
```
<Button
  title="Go to Details"
  onPress={() => navigation.navigate('Details')}
/>
```  
### Navigation method  
- navigation.navigate  
- navigation.push  
- navigation.goBack  
- navigation.popToTop  

## [Tab navigation]  
  Tab navigation will be display at the bottom of the application
### Install library  
```npm install @react-navigation/bottom-tabs```  

### Create tab-based navigation  
```
import { NavigationContainer } from '@react-navigation/native';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
...
<NavigationContainer>
  <Tab.Navigator>
    <Tab.Screen name="Home" component={HomeScreen} />
    <Tab.Screen name="Settings" component={SettingsScreen} />
  </Tab.Navigator>
</NavigationContainer>
```

## [Drawer navigation]
### Install library  
- @react-navigation/drawer  
```npm install @react-navigation/drawer```  
- react-native-gesture-handler & react-native-reanimated  
```
// Expo project  
npx expo install react-native-gesture-handler react-native-reanimated  
// Bare React Native Project  
npm install react-native-gesture-handler react-native-reanimated  
```  
### Create drawer navigation  
Implement ```import 'react-native-gesture-handler';``` to the top of the file  
```
import { createDrawerNavigator } from '@react-navigation/drawer';
const Drawer = createDrawerNavigator();
function MyDrawer() {
  return (
    <Drawer.Navigator>
      <Drawer.Screen name="Feed" component={Feed} />
      <Drawer.Screen name="Article" component={Article} />
    </Drawer.Navigator>
  );
}
```  
### Error case
- [Tried to synchronously call anonymous function from a different thread. with DrawerNavigator]  
  Add ```useLegacyImplementation={true}``` to Drawer to resolve error
```
<Drawer.Navigator useLegacyImplementation={true} initialRouteName="Home" >
     <Drawer.Screen name="HomeStack" component={HomeStack} />
 </Drawer.Navigator>
```


[react-native-screens]: https://reactnavigation.org/docs/getting-started
[Native-stack]: https://reactnavigation.org/docs/hello-react-navigation
[Navigating]: https://reactnavigation.org/docs/navigating
[Tab navigation]: https://reactnavigation.org/docs/tab-based-navigation/
[Drawer navigation]: https://reactnavigation.org/docs/drawer-based-navigation
[Tried to synchronously call anonymous function from a different thread. with DrawerNavigator]: https://stackoverflow.com/questions/71412449/tried-to-synchronously-call-anonymous-function-from-a-different-thread-with-dra