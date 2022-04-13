<div class="questionAnswerArea" id="what-is-appregistry-react-native-cttwm5389g4">

What is AppRegistry react native?

<p>It is an entry point of JavaScript which is used to run all the apps to React Native. All the components of the App root must register themselves with <strong>AppRegistry.registerComponent()</strong>, after that the native system will be able to load the bundle regarding the app. After that, they can run the app simply by invoking <strong>AppRegistry.runApplication()</strong>.</p>

</div>

To "stop" an application when a view should be destroyed, call AppRegistry.unmountApplicationComponentAtRootTag with the tag that was passed into runApplication. These should always be used as a pair.

AppRegistry should be required early in the require sequence to make sure the JS execution environment is setup before other modules are required.