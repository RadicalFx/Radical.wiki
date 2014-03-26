### Introduction

  * [[Building the source code]];
  * [[Included sample applications]];

### How to

  * [[How to: get the view of a given view model|How to get the view of a given view model]];
  * [[How to: bi-directional communication between different windows/views|How to bi-directional communication between different windows views]];
  * [[How to: handle the busy status during async/long running operations|How to handle the busy status during async long running operations]];

### MVVM and UI Composition

  * [[Quick Start (WPF)]];
  * [[Quick Start (WinRT)]];
  * [[Quick Start (WP8)]];

### Radical Presentation: MVVM and UI Composition toolkit

_(__[nuget_][35]_ package: __[Radical.Windows.Presentation_][36]_)_

  * [[Inversion of Control]]:
    * [[Castle Windsor]];
    * [[Autofac]];
    * [[Unity (v2 &amp; v3)]];
    * [[Puzzle Container]] (for WinRT & WP apps);
  * [[Conventions]]:
    * [[Bootstrap conventions]];
    * [[Runtime conventions]];
  * MVVM;
    * [[AbstractViewModel]];
    * [[Validation and Validation Services: ICanBeVallidated|Validation and Validation Services ICanBeVallidated]];
    * [[The boot process demystified]];
      * [[Application shutdown]];
      * [[Singleton applications]];
      * [[WinRT peculiarities]];
    * [[The “IViewResolver”|The IViewResolver]]: how to get view instances at runtime;
      * [[Default view behaviors]];
      * [[Callback expectations]]: intercepting view lifecycle events in the view model;
      * [[Intercepting the view model before it is used]];
    * [[The message broker]];
      * [[Built-in messages]];
      * [[Stand alone message handlers]];
    * Abstract*Memento*ViewModel and the Change Tracking Service;
    * [[Focus management]];
    * [WinRT] Charms handling;
      * [WinRT] Settings Charm Conventions plugin;
  * [[UI Composition]];

### Radical

_(__[nuget_][35]_ package: __[Radical_][58]_)_

  * [The message broker][55];
    * [POCO messages][59];
  * [Property System][60];
  * Entity and EntityCollection;
  * IBindingListView implementation: EntityView;
  * Change Tracking Service;
    * MementoEntity and MementoEntityCollection;
    * Handling change tracking in a simple model;
    * Handling change tracking in collections and complex objects graph;
    * Property Metadata for the Change Tracking Service;
  * System.Enum metadata and localization;
  * Observers: concepts;
    * BrokerObserver;
    * EntityViewListChangedObserver;
    * MementoObserver;
    * PropertyObserver;
  * [Customer Improvement Program][61];

### Radical Windows

_(__[nuget_][35]_ package: __[Radical.Windows_][62]_)_

  * Collections:
    * ObservableEntityCollection;
    * EntityCollectionView;
  * Behaviors:
    * Auto Complete;&nbsp;
    * Cue banner;
    * Drag &amp; Drop;
    * Empty place holder;
    * List view behaviors:
      * Column manager;
      * Column header commanding;&nbsp;&nbsp;
      * Auto size, selected **items** binding, sort and item double click management;
    * [Overlay adorner][63];
      * [Busy status manager][64];
    * Text box:
      * [Command][65];
      * [Auto select][66];
      * [DisableUndoManager][67] (.Net 3.5 only);
    * [Password][68];
    * Window control box;
    * [Generic routed event handler to command behavior][69];
  * Markup:&nbsp;
    * [Editor binding][70];
    * Command bindings:
      * Auto command binding;
      * Behavior auto command binding;
  * Effects:
    * Gray scale
  * Converters:
    * Singleton converters (concepts);
    * BooleanBusyStatusConverter;
    * BooleanToVisibilityConverter;
    * NotConverter;
    * EnumCaptionConverter and EnumDescriptionConverter;
    * NullToVisibilityConverter;
  * Delegate commands;
  * Resizer control;
  * Observers:
    * NotifyCollectionChangedMonitor;

### Radical Design

  * Design time data: concepts;
  * how to;

   [29]: http://radical.codeplex.com/wikipage?title=Building%20the%20source%20code
   [30]: http://radical.codeplex.com/wikipage?title=Sample%20applications
   [31]: https://radical.codeplex.com/wikipage?title=How%20to%3A%20get%20the%20view%20of%20a%20given%20view%20model
   [32]: https://radical.codeplex.com/wikipage?title=How%20to%3A%20bi-directional%20communication%20between%20different%20windows%2Fviews
   [33]: https://radical.codeplex.com/wikipage?title=How%20to%3A%20handle%20the%20busy%20status%20during%20async%2Flong%20running%20operations
   [34]: http://radical.codeplex.com/wikipage?title=Quick%20start
   [35]: http://nuget.org
   [36]: http://nuget.org/packages/Radical.Windows.Presentation (http://nuget.org/packages/Radical.Windows.Presentation)
   [37]: http://radical.codeplex.com/wikipage?title=Inversion%20of%20Control
   [38]: http://radical.codeplex.com/wikipage?title=IoC%3A%20Castle%20Windsor
   [39]: https://radical.codeplex.com/wikipage?title=IoC%3A%20Autofac
   [40]: https://radical.codeplex.com/wikipage?title=IoC%3A%20Unity%20%28v2%20%26%20v3%29
   [41]: http://radical.codeplex.com/wikipage?title=IoC%3A%20Puzzle%20Container
   [42]: http://radical.codeplex.com/wikipage?title=Conventions
   [43]: http://radical.codeplex.com/wikipage?title=Bootstrap%20conventions
   [44]: http://radical.codeplex.com/wikipage?title=Runtime%20conventions
   [45]: http://radical.codeplex.com/wikipage?title=MVVM%3A%20AbstractViewModel
   [46]: http://radical.codeplex.com/wikipage?title=Validation%20and%20Validation%20Services%3A%20ICanBeValidated
   [47]: http://radical.codeplex.com/wikipage?title=The%20boot%20process%20demystified
   [48]: http://radical.codeplex.com/wikipage?title=Application%20Shutdown
   [49]: http://radical.codeplex.com/wikipage?title=Singleton%20Applications
   [50]: http://radical.codeplex.com/wikipage?title=WinRT%20boot%20process%20peculiarities
   [51]: http://radical.codeplex.com/wikipage?title=The%20%E2%80%9CIViewResolver%E2%80%9D%3A%20how%20to%20get%20view%20instances%20at%20runtime
   [52]: http://radical.codeplex.com/wikipage?title=Default%20view%20behaviors
   [53]: http://radical.codeplex.com/wikipage?title=Callback%20expectations
   [54]: http://radical.codeplex.com/wikipage?title=Intercepting%20the%20ViewModel%20before%20it%20is%20used
   [55]: http://radical.codeplex.com/wikipage?title=The%20message%20broker
   [56]: http://radical.codeplex.com/wikipage?title=Message%20Broker%3A%20built-in%20messages
   [57]: http://radical.codeplex.com/wikipage?title=Managing%20Focus%20from%20the%20ViewModel
   [58]: http://nuget.org/packages/Radical (http://nuget.org/packages/Radical.Windows.Presentation)
   [59]: http://radical.codeplex.com/wikipage?title=Message%20broker%3A%20POCO%20Messages
   [60]: http://radical.codeplex.com/wikipage?title=Property%20System
   [61]: http://radical.codeplex.com/wikipage?title=Customer%20Improvement%20Program
   [62]: http://nuget.org/packages/Radical.Windows
   [63]: https://radical.codeplex.com/wikipage?title=Overlay%20adorner
   [64]: https://radical.codeplex.com/wikipage?title=The%20BusyStatusManager
   [65]: https://radical.codeplex.com/wikipage?title=TextBox%3A%20Command
   [66]: https://radical.codeplex.com/wikipage?title=TextBox%3A%20AutoSelect
   [67]: https://radical.codeplex.com/wikipage?title=TextBox%3A%20DisableUndoManager%20%28.Net%203.5%20only%29
   [68]: https://radical.codeplex.com/wikipage?title=Password%20Behaviors
   [69]: http://radical.codeplex.com/wikipage?title=Generic%20routed%20event%20handler%20to%20command%20behavior
   [70]: http://radical.codeplex.com/wikipage?title=Editor%20binding
   [71]: https://www.codeplex.com/site/users/view/topics
   [72]: https://www.codeplex.com/site/login?RedirectUrl=https%3A%2F%2Fradical.codeplex.com%2Fdocumentation%3FFocusElement%3DComment
   [73]: http://developermedia.com/
   [74]: http://codeplex.codeplex.com/wikipage?title=Start%20a%20Project&amp;referringTitle=home&amp;ProjectName=codeplex#Donate
   [75]: https://www.codeplex.com/site/help
   [76]: https://radical.codeplex.com/site/legal/privacy
   [77]: https://www.codeplex.com/site/legal/terms
   [78]: https://www.codeplex.com/site/legal/conduct
  