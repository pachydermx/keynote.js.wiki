# summary
object performs when the page contains the object plays, the object switches its mod or state.

# function
The function preform_animation has two parameters, target and duration. Target is a dictionary contains the target parameters including position, size, angle, opacity, easing and mod. Duration is the length of the animation. The animation will skip if duration is set to 0.

# process
When the function fires, the object will do generally 4 jobs.

## get mod ready
This step finds if mod enabled and subtract these values into new target dictionary for jobs below.

## save target state as current state of the object
This job is for refreshing usage.

## check and calculate
Accurate position and size will be calculated from these value of percentage and alpha.

## perform
Finally, the animation will be performed with the calcucated values.