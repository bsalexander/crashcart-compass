# crashcart-compass

## Vision
We're going to make it easy to find the things you need in a large, chaotic emergency department to give our patients the best care, in the most timely manner.

## The problem
Patient care supplies to support care in the emergency department are often scattered, unorganized, and live in multiple locations. Over time, staff gradually learn, through painfully gained experience, where to find the things they need and where backups may exist when a primary supply has been exhausted. Newer staff however face a learning curve and are slowed down unnecessarily. Even the experienced staff have to take inefficient routes to gather everything they may need for a particular procedure. Supplies are often grouped into Omnicell cabinets with clear fronts which should theoretically make things easier to find but there are so many different cells, that are not easily identified, even this is made difficult. Supplies may became exhausted during busy periods and not restocked in a timely manner. Supplies needed for one procedure may be scattered across different cabinets in multiple locations. All of this leads to inefficiency, delayed care, and frustration for staff.

## The solution
This app will run on handheld devices (Apple or Android) that staff generally keep on their person. When a particular supply, or set of supplies needed for a designated patient care procedure, is needed, a staff member can select it in the app and then be guided to the closest location using augmented reality facilitated by the phone camera and screen.

### Functional requirements
- The app runs locally on the personal device with all supply location and other data stored locally.
    - It will connect periodically to a central server to update location and PAR level data.
- Upon opening the app, the user may select one or more items from a list of supplies. They are then presented with the most efficient (fewest steps) route to collect the supplies needed.
- The route can either be presented as a floor plan, viewed from above, with the route highlighted, or it can be presented using an AR representation of the route using the phone camera with turns overlaid on the real-time picture.
- When the next item to be collected is in line of sight, the cabinet, or section within that cabinet, where the supply is stored should be highlighted for easy identification. 
- If the supply is missing from the indicated location, the user should be able to indicate this with one click or button press and that information sent as soon as possible to the central server for notification to those responsible for stocking.
    - When this happens, if a backup supply location is available, the route should be recalculated to include the new location and the user notified.
    - If no backup location is available, if other types of supplies can be substituted for the missing item, then those options should be offered to the user, and once selected, the route is re-calculated to include them.
- When initially presented with a supply list to choose from, the user may also pick from a list of procedures that automatically group a set of needed supplies to add to the fetch list.

### Non-functional requirements
- No login is required.
- Access to the central server may be restricted to specific wifi network IDs.
- Use a hybrid approach to AR that combines markers and image detection.

## Proof-of-concept
- A version of the app that runs on iOS and can be side-loaded for testing or demonstration.
- No backend server exists.
- There are a limited set of supplies (10) and 1 procedure.
- The POC will include both a map/floor-plan view and basic AR.
- The AR feature can use markers for more rapid implementation, but would like to include some basic image recognition as well.
