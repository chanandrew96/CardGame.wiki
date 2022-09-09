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


[react-native-screens]: https://reactnavigation.org/docs/getting-started
[Native-stack]: https://reactnavigation.org/docs/hello-react-navigation
[Navigating]: https://reactnavigation.org/docs/navigating
[Tab navigation]: https://reactnavigation.org/docs/tab-based-navigation/