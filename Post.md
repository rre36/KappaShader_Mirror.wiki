#### ACES RRT (default Off, not available in Kappa Lite)

This enables the usage of the Reference Rendering Tranform (RRT) for the Academy Color Encoding System (ACES). An approximated fit is used by default due to the performance cost of the full RRT. It is mainly intended for cinematics and screenshots due to the high accuracy.
Relevant here: [ACES, Oscars.org](https://www.oscars.org/science-technology/sci-tech-projects/aces)

#### Temporal Anti-Aliasing (default On)

This enables or disables the usage of temporal anti aliasing to remove jagged edges. it also allows for temporal accumulation of various effects, resulting in better visuals and less noise.

#### Purkinje Sensitivity (default 1.0)

This setting controls how sensitive the purkinje effect is to dark colors. The purkinje effect basically desaturates dark areas in a similar to how the human eye behaves in dark scenes.

#### Upscale Sharpening (default Off)

This setting enables a sharpening filter that is used when the render resolution is below 1x in the optifine settings. This is supposed to give a more sharp result in that scenario. Due to it being a work-in-progress it is disabled by default.

***

### **Exposure**

#### Exposure Minimum Adaptation (default 1.0)

This setting controls the darkest scene the exposure can adapt to. Incresed values raise this limit, causing already dark scenes to potentially get even darker.

#### Exposure Speed (default 1.0)

This controls how fast the auto exposure adapts to different lighting scenarios. Increased values lead to an accelerated adaptation.

#### Use Manual Exposure (default Off)

This setting allows you to set a manual exposure value instead of relying on the auto exposure. It is intended to be used for screenshots and cinematics

#### Exposure (default 14.0)

This setting controls the exposure when Manual Exposure is enabled.

***

### **Camera**

#### Bloom (default On)

This enables or disables bright object "bleeding" into the surrounding image area.

#### Intensity (default 1.0)

This controls how intense the bloom effect is.

#### Motionblur (default On)

This enables or disables the usage of motionblur to make camera movements appear more natural.

#### Samples (default 8)

This controls the amount of iterations used to compute the motionblur. Hiigher values lead to a higher quality blur, at the cost of reducing performance.

#### Size (default 1.0)

This controls the maximum blur size of the motionblur.
