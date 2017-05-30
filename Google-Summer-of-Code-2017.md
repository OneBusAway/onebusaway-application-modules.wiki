## Integration of Bikeshare Information into an Open-source Transportation App

The [General Transit Feed Specification (GTFS)](https://developers.google.com/transit/gtfs/reference/) has revolutionized multi-modal information and open transit data. Started as a simple way to represent fixed route transit systems by TriMet in Portland, Oregon and Google in 2005, GTFS data is now shared publicly by over 1,500 transit agencies worldwide, according to [Transitland](https://transit.land/feed-registry/).

There are exciting new developments in the world of bike share that could potentially mirror the success of the GTFS data format.  The [General Bikeshare Feed Specification (GBFS)](https://github.com/NABSA/gbfs) was launched by the North American Bikeshare Association (NABSA) in 2016 as a standardized way for apps to access information about the availability and location of rental bikes, as well as the capacity of racks where bikes can be returned.

However, unlike the launch of the GTFS format, there currently aren't any open-source tools or projects that demonstrate how GBFS data can be consumed and visualized in a mobile app.

This Google Summer of Code project will help accelerate the adoption and utilization of the GBFS format by implementing open-source tools to consume the data format and visualize it in an existing open-source transportation app.  We plan to use OpenTripPlanner to consume a GBFS feed, and then share that data with the OneBusAway open-source apps - a sample architecture diagram to support the map layer of bikeshare info in OBA is below ([source Google Drawing](https://docs.google.com/drawings/d/1JR7Xvzoh6FE9bNW38G3JWMliFQHNdUpE4zfHQWD8Kig/edit?usp=sharing)):

![image](https://docs.google.com/drawings/d/1JR7Xvzoh6FE9bNW38G3JWMliFQHNdUpE4zfHQWD8Kig/pub?w=755&h=266)

### Tasks

1. **Integrate GBFS data in OpenTripPlanner** - This task will add support to consume GBFS data in the OpenTripPlanner project and make it available via the OpenTripPlanner REST API.  This step is important as it allows mobile apps to request bikes and hubs in a particular geographic region (vs. all bikes in a city, which is supplied by GBFS).  The team will also need to coordinate with the team that TriMet is leading for their [Mobility On Demand Sandbox project](https://trimet.org/mod/#partnerships), as the integration of GBFS into OTP is also part of their roadmap. David Emory from Conveyal has implemented GBFS support as part of the TriMet project in [this branch](https://github.com/opentripplanner/OpenTripPlanner/tree/gbfs). The Center for Urban Transportation Research at USF did [some existing preliminary work](https://github.com/opentripplanner/OpenTripPlanner/pull/2315) on GBFS.  However, at this point the above Conveyal branch should take priority.
    * Set up OpenTripPlanner [GBFS branch](https://github.com/opentripplanner/OpenTripPlanner/tree/gbfs) with two different systems from the [GBFS directory](https://github.com/NABSA/gbfs/blob/master/systems.csv).  We should choose one floating bike-based rental system (I'd suggest [USF Share-A-Bull](https://github.com/NABSA/gbfs/blob/master/systems.csv#L48) in Tampa, FL) as well as a rack-based bike rental system (I'd suggest [BIKETOWN](https://github.com/NABSA/gbfs/blob/master/systems.csv#L12) in Portland, OR).
    * Review existing [real-time configuration documentation for OTP](http://opentripplanner.readthedocs.io/en/latest/Configuration/#real-time-data).  Create step-by-step documentation for setting up and configuring a GBFS system with OpenTripPlanner, building on the existing documentation.
    * Determine if an API call to get bikes without a particular bounding box (geographic "square") is supported (I don't believe it is).  We'll need this for OBA app to request bikes within the current map view of the user (to avoid grabbing all bikes for all systems in every request), so if it doesn't exist implement it.
1. **Visualize bikeshare data in the OneBusAway mobile app** - The [OneBusAway Android](https://github.com/OneBusAway/onebusaway-android) open-source app already has basic support for trip planning via an OpenTripPlanner server.  This project would integrate bikeshare data by pulling the data from OpenTripPlanner and displaying on the map in the app.  Currently only transit trip plans are supported in OneBusAway - this project would also extend trip planning support to include bike/bikeshare.
    * Review [OBA Android Github issue for bikeshare support](https://github.com/OneBusAway/onebusaway-android/issues/402)
    * Implement a default layer for floating bikes and zones/racks in OBA Android
    * Add bikeshare as a mode in trip planning for OBA Android - Check out [OpenTripPlanner Android](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android) to see how this is implemented.
    * Support deep-linking to rent a specific bike - requires [proposal for adding deep links](https://github.com/NABSA/gbfs/pull/25) to be implemented by GBFS vendor/operator

### Progress Reports

See the [Weekly Progress Reports page](https://github.com/OneBusAway/onebusaway-application-modules/wiki/Google-Summer-of-Code-2017-Progress-Reports)

### Resources

* **GBFS**
    * GBFS spec - https://github.com/NABSA/gbfs/blob/master/gbfs.md
    * GTFS Feeds:
        * Global directory - https://github.com/NABSA/gbfs/blob/master/systems.csv
        * USF Share-A-Bull GBFS Feed - https://usf.socialbicycles.com/opendata/gbfs.json
        * BIKETOWN (Portland, OR) GBFS Feed - http://biketownpdx.socialbicycles.com/opendata/gbfs.json
    * Example [bikeshare layer visualization](https://maps.usf.edu/#layers/bike_stations) in the USF Maps App for floating bikes in Tampa, FL on USF Tampa campus
    * [Proposal for adding deep links](https://github.com/NABSA/gbfs/pull/25) to GBFS spec to rent a specific bike

* **Conveyal/TriMet OpenTripPlanner GBFS integration with OTP**
    * GBFS implementation branch - https://github.com/opentripplanner/OpenTripPlanner/tree/gbfs
    * Documentation for configuring above GBFS branch to consume GBFS feed - https://github.com/opentripplanner/OpenTripPlanner/pull/2453/files#diff-7b182d5ba2fea830f66aca8de9366067R521
    * Dev server with OTP Bikeshare API endpoint (this OTP server is consuming the Portland [Biketown GBFS API](https://github.com/NABSA/gbfs/blob/master/systems.csv#L12)) - http://trimet.dev.conveyal.com:8001/otp/routers/default/bike_rental
    * Dev server with bikeshare UI - http://trimet-mod-dev.conveyal.com/
    * Software that is used for the above OTP server with bikeshare UI - combination of [otp-react-redux](https://github.com/opentripplanner/otp-react-redux/tree/bikeshare-overlay) and [trimet-mod-otp](https://github.com/conveyal/trimet-mod-otp).

* **OBA Android**
    * Existing Github issue for [adding bikeshare](https://github.com/OneBusAway/onebusaway-android/issues/402) to OBA Android
    * Configuring OBA Android for [your own OBA and OTP servers](https://github.com/OneBusAway/onebusaway-android/blob/master/CUSTOM_SERVERS.md)
    * We use [Jackson](https://github.com/FasterXML/jackson) and the [OTP POJOs library project](https://github.com/CUTR-at-USF/opentripplanner-pojos/wiki) communicate with OTP server via data-binding.  I believe we'll need to add new POJOs for the OTP bike_rental API endpoint ( e.g., http://trimet.dev.conveyal.com:8001/otp/routers/default/bike_rental) to support the "Layer" feature.

* **[OpenTripPlanner Android](https://github.com/CUTR-at-USF/OpenTripPlanner-for-Android)**
    * Has existing bikeshare support.  Take a look at this for how we might integrate bikeshare into trip planning UX.

Expected skillset for a student working on this project includes:

* Java (Android is preferred)
* [Maven](https://maven.apache.org/)
* [Git](https://git-scm.com/) (and preferably Github)

Expected completed coursework includes typical introductory Computer Science classes, for example:

* Data structures
* Object-oriented programming
* Introduction to algorithms

Mentors for this project are:

* [Sean J. Barbeau, Ph.D.](https://twitter.com/sjbarbeau) - Center for Urban Transportation Research @ University of South Florida
* [Sean Óg Crudden](https://www.linkedin.com/in/sean-%C3%B3g-crudden-7ab10b9/) - Irish Rail
* [Stefan Steiniger](https://www.linkedin.com/in/stefan-steiniger-8749753/) - Pontificia Universidad Católica de Chile
* [Aaron Brethorst](https://twitter.com/aaronbrethorst) - OneBusAway Open-source Project

Questions about this project should be directed to the [onebusaway-developers group](https://groups.google.com/forum/#!forum/onebusaway-developers) or the [OneBusAway Slack Group](https://onebusaway.herokuapp.com/) (and specifically the `#gsoc-2017` channel).  Questions specific to OpenTripPlanner are best directed to the [OpenTripPlanner Developers Group](https://groups.google.com/forum/#!topic/opentripplanner-dev).