##Adding the Button Framework and Bundle to your project

#### 1. Get latest release
Start by downloading the [latest Button framework](https://github.com/usebutton/button-ios/releases/latest)

#### 2. Add the framework and bundle into your project
Drag `Button.framework` and `Button.bundle` into your project and make sure to check the "Copy items if needed" box.
<img src="https://cloud.githubusercontent.com/assets/1057077/10678440/5472bbe2-78e0-11e5-9679-36a580194baa.gif" width="70%" alt="add-framework-bundle"/>

#### 3. Update your build settings
In your target's build settings, you'll need to pass the `-ObjC` flag to “Other Linker Flags”. This ensures that the Button SDK categories get linked into your app. <br/>
<img src="https://cloud.githubusercontent.com/assets/1057077/10678668/d848abd8-78e1-11e5-91eb-08eba5b9c73b.gif" width="70%" alt="pass-objc-flag" />

#### 4. Set up your Button
You should now have the Button framework and bundle properly added to your project. Follow along with the [Button Integration Guide](https://www.usebutton.com/developers/ios-guide/integration-guide#add-schemes-to-your-infoplist) to set up your Button.