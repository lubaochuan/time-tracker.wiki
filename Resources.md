# Developer Resources
## Routing and navigation
* https://docs.expo.io/versions/latest/guides/routing-and-navigation.html

## Facebook login with firebase 
https://docs.expo.io/versions/latest/guides/using-firebase.html

## native-base
* https://scotch.io/tutorials/nativebase-the-missing-piece-of-react-native
* UI components https://nativebase.io/
* example react-navigation https://docs.nativebase.io/docs/examples/navigation/StackNavigationExample.html
* native-base todo app with firebase http://technoetics.in/simple-todo-app-using-reactnativefirebase-nativebase/

## redux-from
* redux-form https://medium.com/wolox-driving-innovation/https-medium-com-wolox-driving-innovation-easy-forms-in-react-native-with-redux-form-1cdc16a9a889
* native-base with redux-form http://docs.nativebase.io/docs/examples/ReduxFormExample.html
* no redux-form https://medium.com/@steida/the-boring-react-redux-forms-a15ee8a6b52b
* redux-form tricks https://hackernoon.com/using-forms-in-react-redux-tips-and-tricks-48ad9c7522f6
* use redux-form with native-base to implement picker https://github.com/GeekyAnts/NativeBase/issues/349

 
## react-native 
* https://github.com/react-native-training/react-native-elements
* https://github.com/xgfe/react-native-datepicker
* form picker https://streetsmartdev.com/creating-form-select-component-in-react-native/
* todo app with hour picker https://github.com/unbug/TodoRN
* integrate native-base (dropdown select and checkbox) with redux-form discussion https://github.com/GeekyAnts/NativeBase/issues/349
* code example https://gist.github.com/maotora/10c705234143467dce4713b5d491fd4a

## moment
* moment https://www.webpagefx.com/blog/web-design/javascript-dates-moment-js/

## date-picker
* integrate native-base (dropdown select and checkbox) with redux-form 
  * discussion https://github.com/GeekyAnts/NativeBase/issues/349
  * code example https://gist.github.com/maotora/10c705234143467dce4713b5d491fd4a

## App Deployment
* https://docs.expo.io/versions/latest/guides/building-standalone-apps.html
* https://facebook.github.io/react-native/docs/running-on-device.html
* https://medium.com/react-native-development/deploying-a-react-native-app-for-ios-pt-1-a79dfd15acb8
* https://github.com/acomito/expo-to-appstore-checklist
* https://github.com/react-community/create-react-native-app/blob/master/EJECTING.md


## Screencast and animated gif
* https://gist.github.com/paulirish/b6cf161009af0708315c
* https://ezgif.com/

## Misc
array sorting:
```
var points = [40, 100, 1, 5, 25, 10];
points.sort(function(a, b){return a-b});

array = [{x:1},{x:2},{x:4}]
newValue = 2
array.map(item => item.x==newValue).reduce((a,b)=>a||b)

array = [{x:1},{x:2},{x:4}]
newValue = 1
array.filter(item => item.x>newValue)

"2017-10-20".substring(0, 7)

JS groupby https://www.consolelog.io/group-by-in-javascript

when to fetch data https://daveceddia.com/where-fetch-data-componentwillmount-vs-componentdidmount/

Array.prototype.groupBy = function(prop) {
  return this.reduce(function(groups, item) {
    var val = item[prop]
    groups[val] = groups[val] || [];
    groups[val].push(item)
    return groups
  }, {})
}

array unshift https://www.w3schools.com/jsref/jsref_unshift.asp
var fruits = []
fruits.push("Kiwi")
fruits.unshift("Apple")
console.log(fruits)

array push https://www.w3schools.com/jsref/jsref_push.asp
var fruits = []
fruits.push("Kiwi")
fruits.push("Apple")
console.log(fruits)

rounding to 1 decimal point
discount = (100/60).toFixed(1);
discount2 = 99.999.toFixed(1);
console.log(discount + "  " + discount2);

JS object spread
obj = {x:1, y:'2'}
obj1 = {x:obj.x.toString()}
obj2 ={...obj, ...obj1}
console.log(obj2)

json to csv conversion
https://www.npmjs.com/package/react-csv

react-native mail
https://github.com/chirag04/react-native-mail

reset stack navigator when navigating back to it
https://github.com/react-navigation/react-navigation/issues/1493

https://forums.expo.io/t/how-to-use-device-storage-with-react-native/2728

fix npm issues
https://gist.github.com/rcugut/c7abd2a425bb65da3c61d8341cd4b02d
https://www.kevinallenrodriguez.com/blog/fixing-npm-on-macos-for-homebrew-users/
completely uninstall node
https://stackoverflow.com/questions/11177954/how-do-i-completely-uninstall-node-js-and-reinstall-from-beginning-mac-os-x
```

