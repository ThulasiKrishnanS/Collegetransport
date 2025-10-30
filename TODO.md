# TODO: Implement Location Unmarking After Stopping Sharing

## Information Gathered
- **DriverApp.js**: Contains `stopLocationSharing` function that stops geolocation watching and sets sharing status to false, but does not notify the backend to remove the location from the map.
- **BusLocation.js**: Displays bus locations fetched from `/api/getLocations` endpoint, which queries the `bus_location` table. Locations remain on the map even after stopping sharing.
- **server.js**: Handles socket events for location updates, but no event for stopping sharing and removing location from database.
- **tracking.js**: Backend route for fetching locations, no filtering for active/inactive sharing status.

## Plan
1. **Modify DriverApp.js**: Add socket emit for 'stopSharing' event when stopping location sharing, passing the busId.
2. **Modify server.js**: Add socket event handler for 'stopSharing' to delete the location record from `bus_location` table for the given busId.
3. **Update BusLocation.js**: Ensure real-time updates remove the marker when location is deleted (already handled by socket 'locationUpdate' but since we're deleting, need to handle removal).
4. **Test the functionality**: Verify that stopping sharing removes the bus from the map.

## Dependent Files to be Edited
- `Transport_Management_System/tms/src/Frontend/pages/DriverApp.js`
- `Transport_Management_System/tms/src/Backend/server.js`
- `Transport_Management_System/tms/src/Frontend/pages/BusLocation.js` (minor update for removal handling)

## Followup Steps
- Test the location sharing start/stop functionality.
- Verify that the map updates in real-time when sharing is stopped.
- Ensure no errors in console logs.
