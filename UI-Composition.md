Radical offers a fully flagged UI Composition engine based on the concept of regions.

> A `UI Composition` sample is available in the [Radical-Samples repository](https://github.com/RadicalFx/radical-samples/tree/master/Modules).

## Concepts

A `region` is a named injectable portion of the UI where other components can inject their on content. A region is *attached* to a `DependencyObject` on the UI, depending of the type of the object the region is attached to the region behavior changes. Radical has 3 different main region types:

* `IContentRegion<T>`: a content region is thought for a `ContentPresenter` or a `ContentControl` UIElement, it can host one single content at a time and each time a new content is set the previous one will be removed;
* `IElementsRegion<T>`: an elements region can host multiple contents at a time, it is thought for a `Panel` UIElement, so each WPF control that inherits from panel, such as the `StackPanel`, can be used with an `IElementsRegion`; Content from an `IElementsRegion` can be added or removed and will be avaialable depending on the logic impelmented by the underlying UIElement;
* `ISwitchingElementsRegion<T>`: a switching elements region is an element region that, other than being able to host multiple elements at a time, has also the concept of an active element that can change over time; a typical sample is a `TabControl` where each `TabItem` can be seen;

Each region is characterized by 2 main attributes:

* is owned by a `Region Manager`, an `IRegionManager` implementation;
* has a unique name in the set of regions owned by the same region manager;

A `RegionManager` is automatically created by the UI Composition engine as soon as a region is added to a `View`, a `RegionManager` is bound to a WPF `Window` instance.

### Nesting

Regions can be nested as preferred, a Window can contain a region that at runtime will contain another region and so on without limitations. For example the following is a valid `logical tree`:

	Window
	  -> Grid
	     -> ContentPresenter
	        -> IContentRegion<ContentPresenter>
	          -> UserControl
	            -> Grid
	              -> StackPanel
	                -> IElementsRegion<StackPanel>

In the above sample one single RegionManager will be created at runtime. 

## Region Setup

### Region markup definition

First define a region in the XAML where is needed:

```xaml
<Window x:Class="Samples.Presentation.MyView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
             xmlns:rg="http://schemas.topics.it/wpf/radical/windows/presentation/regions"
             xmlns:i="http://schemas.microsoft.com/expression/2010/interactivity"
             mc:Ignorable="d" 
             d:DesignHeight="300" d:DesignWidth="300">
    <Grid>
        <ContentPresenter rg:RegionService.Region="{rg:ContentPresenterRegion Name=MyRegion}" />
    </Grid>
</Window>
```

Remarks:

* The `rg` namespace declaration pointing to the Radical region namespace `http://schemas.topics.it/wpf/radical/windows/presentation/regions`;
* A region is attached to a `UIElement` via the `Region` attached property of the `RegionService` element;
* A region is declared as a markup extension whose primary role is to define the region type and the region name;

As soon as we define a region the UI Composition engine will create a `RegionManager` to host the region, RegionManager whose lifecycle is **bound** to the lifecycle of the hosting `Window`. If the region is defined in a `UserControl` the RegionManager lifecycle will be **bound** to the lifecycle of the `Window` hosting the UserControl.

### Region Injection

#### Manual

```csharp
class MyViewLoadedHandler : MessageHandler<ViewLoaded>, INeedSafeSubscription
{
	public IViewResolver ViewResolver{ get; set; }
	public IConventionsHandler Conventions{ get; set; }
	public IRegionService RegionService{ get; set; }

	protected override bool OnShouldHandle( ViewLoaded message )
	{
		return message.View is Samples.Presentation.MyView;
	}

	public override void Handle( ViewLoaded message )
	{
		if ( this.RegionService.HoldsRegionManager( message.View ) )
		{
			var view = this.viewResolver.GetView<MyRegionView>();

			var region = this.RegionService.GetRegionManager( message.View )
				.GetRegion<IContentRegion>( "MyRegion" );

			region.Content = view;
		}
	}
}
```
Resources:

* Radical built-in messages: https://github.com/RadicalFx/radical/wiki/Built-in-messages
* Runtime conventions: https://github.com/RadicalFx/radical/wiki/Runtime-conventions

#### Automatic (aka Partial regions)

#### Regions and MVVM

## Region implementations

### ContentPresenterRegion

### PanelRegion

### TabControlRegion

## Implementing a custom region