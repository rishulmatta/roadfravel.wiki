## Map Operations

The backbone of this project is the Map based UI and the seamless integration with search controls. To begin with below is the hierarchy of the controllers that operate on the UI (AngularJS prototypical scope inheritance ) : 

    -GlobalCtrl
      -MapCtrl
        -SearchCtrl
        -OfferCtrl

Now apart from this there is an extension of the Marker object which has couple of properties added on top of the default google makrker's properties. There is a SourceMakrer and a DestinationMarker. These all are for now on window scope. I KNOW THIS IS BAD CHILL! Will change the architecture once I finalize on the UI.
