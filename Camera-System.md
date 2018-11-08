Purpose of this page is to gather ideas and concerns about the camera system.

# Goal

The goal of the camera system is to be able to:

- capture the ball location in three dimensions, at a high enough frame rate to accurately determine hits and goals
- capture the location and angle of the figurines

# Positioning

The camera's should be positioned such that:

- there is enough separation between the cameras to reasonably accurately determine the position of the ball in all three known spatial dimensions
- there is maximum visibility of the ball when it travels underneath the bars
- there is minimal obstruction by players' opaque heads

# Camera specs

Depending on whether we want to use infrared to track the game components, an easily removable IR filter could be advisable.

The frame rate needs to be high enough to be able to track extremely fast shots. 120fps seems sufficient for most. Also it needs to be able to do this in a high enough resolution; considering the table is 142cm in length, a 1280 pixel wide image from the most optimal position (i.e. directly above the center of the field, facing straight down, assuming an isometric projection and no lens distortion) could theoretically yield a precision of 1.1mm, though in reality this will probably be far less precise.

# Concerns
Rigidity of the construction could be a concern; if the software can compensate for changing camera position/angles then rigidity is not much of an issue. Otherwise we'd have to somewhat be able to guarantee a certain position and angle.