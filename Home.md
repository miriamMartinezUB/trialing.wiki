This is a cross-platform application, which has been manually tested on chrome and an android mobile phone.

### The main functionalities of this application are:
- **Medication** schedule**: Allows users to view their daily medication schedule.
- **Reminders**: Users receive reminders when it is time to take their medication. Unfortunately, it has only been developed for android devices, when the application is open and in the background.
- **Medication Log**: Users can record each dose taken and view their history.

### Code structure:
[BloC](https://bloclibrary.dev/) has been used as state management, and it has been decided to separate the code by features.

- **Common**: We have all the common services and BloC that will be used throughout the application, inside the set_up file we can see how all the services and Bloc Providers are initialised.
- **Data**: We find a local database where we fill in the necessary static data of the application, such as medicines for example.
- **Domain**:The data model is defined, see more in [Domain](https://github.com/miriamMartinezUB/trialing/wiki/Domain)
- **Features**:It is divided by features, which allows it to be encapsulated and eminent without affecting the rest of the application.  There are three main functionalities: the medication plan, the history and the configurations. In each of them we can find its views, its BloC and its service if required. In the service, we define the logic so as not to mess up the BloC.
- **Resources**: We find resources that we use throughout the application, such as dimensions or the colour palette, plus constants definition that avoids having hardcoded code.
- **Utils**: We find extensions, where extra functions are implemented that may be useful for the development of the logic.
- **Views**: All the components that are used can be found in various parts of the application.

Outside lib we can find the images inside assets/images and the jsons with the texts inside locale.

**Things that are missing:**
- Unit tests.
- Implementation of reminders for iOS, see why they don't work on android if the application is not in the background or open.
- Improve documentation.
- Add medication details view, like the prospectus view.