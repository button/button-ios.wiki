In the Button iOS SDK v4.0, there are a few changes which mean you’ll have to modify the code you use to prepare and display a Button.

These two changes are:

- The way that you pass context to a Button has changed to a more structured, well-defined context taxonomy. Rather than arbitrary keys with values, you interact with strongly typed objects letting you know what can be passed and decreasing the chance of creating invalid context.

- There’s now a way to determine whether a given Button will display an action when passed specific context. This has previously been private functionality which if you used, you will have to make some changes to.


####Preparing a Button for display

The method for preparing a Button for display has changed from `prepareForDisplayWithContext:completion:` to `prepareWithContext:completion:` and now takes a strongly typed `BTNContext` object.

e.g.
```objc
BTNVenue *venue = [BTNVenue venueWithId:@"abc123" venueName:@"Parm" latitude:40.7237889 longitude:-73.997];
[self.button prepareForDisplayWithVenue:venue completion:NULL];
```

Becomes…

```objc
BTNLocation *subjectLocation = [BTNLocation locationWithName:@“Parm” latitude:40.7237889 longitude:-73.997];
BTNContext *buttonContext    = [BTNContext contextWithSubjectLocation:subjectLocation];

[self.button prepareWithContext:buttonContext completion:NULL];
```


####Determining whether a Button will display

This is a newly-added public method, but has been used privately by some partners for a while. There is now a `willDisplayButtonWithId:context:completion:` method which will let you know ahead of time whether a Button will display. In this way, you will be able to only show the Button when you are confident that it will populate in cases where it negatively effects your UI to remove it later.

Note: `BTNRideService` is now deprecated and you should update any uses to use `willDisplayButtonWithId:context:completion:`.

Example usage:
```objc
[[Button sharedButton] willDisplayButtonWithId:@“btn-xxxxxxxxxxx” context:context completion:^(BOOL willDisplay) {
	// willDisplay tells you whether to show the Button
 }];
```

#### Requesting Permissions
`BTNLocationManager` is no longer public.

If you are using:
```objc
+[BTNLocationManager allowButtonToRequestLocationPermission:]
``` 
you should now call:
```objc
+[Button allowButtonToRequestLocationPermission:]
```
Learn more about allowing Button to request [location permissions](https://www.usebutton.com/developers/ios-guide/#requesting-permissions).