# Creating an Interactive Button

## In Interface Builder

Drag a view into the desired position in your storyboard or xib file in Interface Builder.  The view will need to have a minimum height of 82pt and should be the full width of the screen. In the inspector, change the class of the view to `BTNInteractiveButton` and connect an outlet to your view controller class or similar where you can access it in code. You can adjust the look via the [Visual Customization](#visual-customization) properties.


## In Code

Import Button into your view controller or class that you'll be creating your interactive button and declare a `BTNInteractiveButton` property. 

```objc
@import Button;

...

@property (nonatomic, strong) BTNInteractiveButton *interactiveButton;
```

In your `-viewDidLoad` implementation or similar create a new `BTNInteractiveButton`, assign it to the property you created, and lay it out full width with a minimum height of 82pt.

```objc

- (void)viewDidLoad {
	[super viewDidLoad];
	
	// Frame based layout
	// CGRect frame = CGRectMake(0.0, 100.0, CGRectGetWidth(self.view.bounds), 82.0);
	// self.interactiveButton = [[BTNInteractiveButton alloc] initWithFrame:frame];
	
	
	// Auto layout
	self.interactiveButton = [[BTNInteractiveButton alloc] init];
	
	self.interactiveButton.translatesAutoresizingMaskIntoConstraints = NO;
	
	NSDictionary *views = @{ @"button": self.interactiveButton };
    [self.view addConstraints:
     [NSLayoutConstraint constraintsWithVisualFormat:@"H:|[button]|"
                                             options:0 metrics:nil views:views]];
    [self.view addConstraint:
     [NSLayoutConstraint constraintWithItem:self.interactiveButton
                                  attribute:NSLayoutAttributeCenterY
                                  relatedBy:NSLayoutRelationEqual
                                     toItem:self.view
                                  attribute:NSLayoutAttributeCenterY
                                 multiplier:1.0 constant:0.0]];
}

```


## Fetching an App Action

Your interactive button will be in the loading state until you pass it a `BTNAppAction`. You can retrieve a `BTNAppAction` by fetching one with your button Id and context. In the completion handler of the fetch method, you can pass the app action to your interactive button.

```objc
[[Button sharedButton] fetchAppActionWithButtonId:@"YOUR_BUTTON_ID" context:YOUR_CONTEXT completion:
^(BTNAppAction *appAction, NSError *error) {
	[self.interactiveButton prepareWithAppAction:appAction];
}];
```

If an app action is not returned, you are responsible for hiding the interactive button. You may want to fetch the app action ahead of time to decide whether or not to show the button and refetch it again later when you're ready to display it. It's important to note here that the Button SDK caches the app action for a period of time and subsequent calls to `-fetchAppActionWithButtonId:context:completion:` will not make additional network requests if the data is still fresh. 

For example:

```objc

// As soon as you have the context available
[[Button sharedButton] fetchAppActionWithButtonId:@"YOUR_BUTTON_ID" context:YOUR_CONTEXT completion:^(BTNAppAction *appAction, NSError *error) {
	self.interactiveButton.hidden = appAction == nil;
}];

...

// When you're ready to show the button
[[Button sharedButton] fetchAppActionWithButtonId:@"YOUR_BUTTON_ID" context:YOUR_CONTEXT completion:^(BTNAppAction *appAction, NSError *error) {
	if (appAction && !error) {
		self.interactiveButton.hidden = NO;
		[self.interactiveButton prepareWithAppAction:appAction];
	}
}];
```


## Visual Customization

Interactive buttons have attributes that can be adjusted to match the visual appearance in your app. 

- `iconSize` - Adjusts the width and height of the icon (default: 16.0).

- `iconLeftPadding` - Adjusts space between the left edge of the button and the icon (default: 15.0).

- `iconLabelSpacing` - Adjusts the spacing between the icon the text label (default: 8.0).

- `inventoryLeftPadding` - Adjusts the left resting position of the first inventory item (default: 15.0).
