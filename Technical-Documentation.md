- animation progresses from the least timepoint (day 1 typically) to the greatest timepoint (longest duration of any one individual)
- each bubble represents an individual in the data
- at any given timepoint all individuals in a given state should be displayed at the corresponding focus


## Controls
allows the user to manipulate the animation

- located at the top above the sidebar and controls
- spans the full width of the webpage

#### speed
allows the user to change the speed of the animation

- three options by default:
  - slow: one tick per second
  - medium: two ticks per second
  - fast: 20 ticks per second

#### pause/play
stops/starts the animation

- icon should display a pause symbol while animation is playing
- icon should display a play symbol while animation is paused

#### step
advances the animation by one tick

- the animation should pause on click
- the timepoint should advance one unit

#### timepoint
allows the user to input a specific timepoint

- minimum: 1
- maximum: maximum duration of a single individual in the data

#### reset
resets the animation to the start

- timer updates to 1
- all points return to original position
- modal overlay starts from the beginning

#### events
controls which events count toward the bubble aesthetic

- bubbles update on change
- if no events are selected all bubbles look the same
- if no events are selected the legend disappears

#### aesthetic
controls the color and/or size of the bubbles

- color: bubbles are all the same size and the number of events dictates the color
- size: bubbles are all the same color and the number of events dictates the size
- both: number of events dictates the size and color

## Sidebar
provides information about the animation

- located to the left of the canvas and beneath the controls
- contains the legend, the timer, and the cumulative number of events frequency table
- same height as animation
- 20% of the width of the webpage

#### legend
defines the aesthetic of the bubbles

- aesthetic:color - rectangular legend of the [red-yellow-green color scheme](https://github.com/d3/d3-scale-chromatic/blob/v2.0.0/README.md#interpolateRdYlGn)
- aesthetic:size - sequence of circles from small to large
- aesthetic:both - sequence of circles from small to large colored with the [red-yellow-green color scheme](https://github.com/d3/d3-scale-chromatic/blob/v2.0.0/README.md#interpolateRdYlGn)
- invisible if no events are selected

#### timer
a text-based timer with an animated circle that indicates the completion percentage of the animation

- timer displays the number of units of time the have passed
- circle visualizes the completion percentage of the animation
- completion percentage is displayed inside the circle

#### table
a frequency table of the cumulative number of each event

- event type appears in the first column
- frequency appears in the second column

## Canvas
the animation itself: a solar system with one or more states in each orbit and the base state in the center

- located to the right of the sidebar and beneath the controls

#### background
contains the orbits as well as any static bubbles - individuals whose state never changes

- static bubbles appear at the beginning of the animation behind the non-static bubbles
- orbits appear behind the bubbles and the focus annotations
- orbits pulse depending on the number of individuals moving in less the number of individuals moving out

#### middle ground
contains the (non-static) bubbles

- appears in front of the orbits
- appears behind the focus annotations

#### foreground
contains the focus annotations

- appears in front of bubbles
- displays name of the event
- displays percentage of all individuals at given focus at given timepoint

#### modal
displays the explanatory and informational text

- appears in the center of the canvas
- each text item appears for 15 seconds
- text fades in and out for one second