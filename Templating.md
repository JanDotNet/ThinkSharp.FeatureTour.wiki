Note: Templating is available in the licensed version only. See [FeatureTour.de](http://featuretour.de) for details.

It is possible to create a custom control template for the whole popup. The demo application contains the [OrginalTheme](https://github.com/JanDotNet/ThinkSharp.FeatureTour/blob/master/ThinkSharp.FeatureTour.Demo/Themes/OrginalTheme.xaml) as well as one [ExampleTheme](https://github.com/JanDotNet/ThinkSharp.FeatureTour/blob/master/ThinkSharp.FeatureTour.Demo/Themes/ExampleTheme.xaml) that is slightly different.

# Custom View Model
With version 1.2.0, it is also possible to use a custom view model behind the popup. That may be helpful for advanced scenarios when using custom templates.

To use a custom view model, just set the factory method as shown below:

`FeatureTour.SetViewModelFactoryMethod(tourRun => new CustomTourViewModel(tourRun));`

Note that the custom view model has to derive from `TourViewModel`: 

    public class CustomTourViewModel : TourViewModel
    {
        public CustomTourViewModel(ITourRun run)
            : base(run) { }

        public string CustomProperty => "Any Text";
    }